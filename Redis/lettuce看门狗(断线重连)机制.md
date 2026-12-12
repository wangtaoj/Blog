### 前言

**Lettuce默认自带自动断线重连机制**，基于 Netty 的事件驱动架构实现，在连接意外断开时会自动在后台尝试恢复连接，而无需业务代码手动重建。

###  核心重连机制

#### 自动触发重连（`autoReconnect`）

- Lettuce 的 `ClientOptions` 中，`autoReconnect` 默认为 **`true`**。
- 当 Netty 监测到底层 TCP 连接断开（如 `channelInactive` 事件触发，非主动调用 `close()`）时，Lettuce 的 `ConnectionWatchdog`（连接看门狗）会接管并启动后台重连任务。

#### 指数退避重试策略（Exponential Backoff）

- 为了避免在 Redis 宕机或网络抖动期间引发“重连风暴”，Lettuce 默认采用指数退避算法计算每次重试的间隔时间：
- 初始延迟极短（通常为 1ms ~ 100ms 级别）。
- 每次重连失败后，等待时间成倍增加，直到达到上限（默认最大延迟为 **30 秒**）。
- 一旦重连成功，退避计数器会重置。

#### 断线期间的请求缓冲（`DisconnectedBehavior`）
在连接断开但尚未重连成功的窗口期，业务线程发出的 Redis 命令如何处理，取决于 `ClientOptions.DisconnectedBehavior` 配置：

- **`DEFAULT`（默认）**：当 `autoReconnect=true` 时，新发出的命令会被放入内存缓冲队列（`disconnectedBuffer`）中等待，重连成功后按顺序重新发送；如果设置了命令超时时间（`timeout`），等待超时的请求会直接抛出 `RedisCommandTimeoutException`。
- **`ACCEPT_COMMANDS`**：无论是否开启自动重连(无需设置`autoReconnect=true`)，都允许将命令放入缓冲队列。
- **`REJECT_COMMANDS`**：断线期间直接拒绝新命令，立即抛出 `RedisException`（快速失败，适合对响应延迟极其敏感的场景）。

#### 状态自动恢复

- 重连成功后，Lettuce 会自动恢复连接原有的上下文状态，包括：身份认证（`AUTH`）、选择的数据库（`SELECT db`）、客户端名称（`CLIENT SETNAME`）以及 Pub/Sub 订阅频道等。
- 新 Channel 绑定到原 `DefaultEndpoint` 上（在 Lettuce 中，`StatefulRedisConnection` 实例本身是复用的，底层替换了 Netty `Channel`）。

#### 如果队列中积压的命令超时时间已经到了，恢复后还会把命令发送到服务端吗

当队列中积压的命令到达超时时间（`Timeout`）后，Lettuce 会将其标记为已完成/取消（Failed with `RedisCommandTimeoutException`）；重连恢复后，Lettuce 在清理和重放缓冲队列时，会跳过这些已经超时或取消的命令，**不会再将它们发往 Redis 服务端**。

在 Lettuce（如 `DefaultEndpoint` 和 `CommandHandler`）的处理链路中，这主要由以下两个机制保证：

1. **超时触发时的状态变更（`CommandExpiryWriter`）**
- 命令在提交时会注册一个超时定时任务（基于 Netty 的 `HashedWheelTimer`）。
- 一旦超过设定的超时时间，定时器触发，命令的 `Future` 会立即以 `RedisCommandTimeoutException` 结束（调用 `completeExceptionally`），此时该命令对象（`RedisCommand`）的 `isDone()` 或 `isCancelled()` 状态变为 `true`。
- 业务线程此时就会收到超时异常，不再阻塞等待。
2. **重连恢复时的过滤（`DefaultEndpoint.drainQueuedCommands`）**
- 当底层连接重连并重新激活（`notifyChannelActive`）后，Lettuce 会遍历断线缓冲队列（`disconnectedBuffer`），准备将积压的命令重新刷入网络通道。
- 在写入通道之前，Lettuce 会检查每个命令的状态（`!command.isDone()`）：
- **已超时/已取消的命令**：直接丢弃并清理，**不会写入 Socket 发送给服务端**。
- **尚未超时的命令**：按入队顺序正常写入 Netty Channel 发往服务端执行。

#### 恢复后，原连接上的队列如何处理

Lettuce 实际上维护着**两个不同阶段的队列**，重连恢复时，**只有“已发出但未收到响应”的命令会被取消，而“在断线期间积压在缓冲队列中且未超时”的命令会被保留并重新发送**。

两类队列的区别与处理方式

| **队列名称（内部概念）**                                     | **存放的命令状态**                                           | **重连恢复时的处理方式**                                     | **原因说明**                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **1. `stack`（已发送队列 / In-flight 队列）** *(位于 `CommandHandler` 中)* | 连接断开**前**，已经通过原 Netty Channel 写入 TCP 发送缓冲区、正在等待 Redis 响应的命令。 | **全部取消并清理** （抛出 `RedisException: Connection reset` 或关闭异常）。 | 因为底层 TCP 连接已断，客户端无法确认服务端到底有没有收到或执行这些命令，为防止非幂等操作重复执行，必须直接报错交给业务层处理。 |
| **2. `disconnectedBuffer`（断线缓冲队列）** *(位于 `DefaultEndpoint` 中)* | 连接断开**后**，由于开启了自动重连（`autoReconnect=true`）或 `ACCEPT_COMMANDS`，尚未发往网络的积压命令。 | **保留未超时的命令并重发** （跳过已超时 `isDone()` 的命令，其余按序写入新 Channel）。 | 这些命令在断线期间根本没有发出过，不存在重复执行的风险，因此重连成功后会继续正常执行。 |

**阶段 1：连接突然断开（`channelInactive` 触发）**
- `CommandHandler` 检测到原 Channel 失活。

- **清理原连接上未完成的请求**：立即遍历原连接上的 `stack` 队列（已发出未响应的命令），将它们全部标记为失败/取消（`completeExceptionally`），并清空 `stack`。

- *注：在部分配置下（如开启 `cancelCommandsOnReconnectFailure` 或关闭 `autoReconnect`），也会直接清理 `disconnectedBuffer`；但在默认配置下，`disconnectedBuffer` 会被保留。**

**阶段 2：断线重连窗口期**

- `ConnectionWatchdog` 在后台按指数退避尝试重连。

- 此时业务线程新发起的请求会进入 `DefaultEndpoint` 的 `disconnectedBuffer` 队列排队。

- 如果排队期间某些命令触发了 `commandTimeout` 超时，它们会被标记为 `isDone() == true`（抛出超时异常）。

**阶段 3：新连接建立并激活（`notifyChannelActive` 触发）**

- 新 Channel 绑定到原 `DefaultEndpoint` 上（在 Lettuce 中，`StatefulRedisConnection` 实例本身是复用的，底层替换了 Netty `Channel`）。

- `DefaultEndpoint` 执行 `drainQueuedCommands()`（排空缓冲队列）：

- 从 `disconnectedBuffer` 头部逐个取出命令。

- 检查 `!command.isDone()`（即未超时、未被业务主动 `Future.cancel()`）。

- **未超时的命令**：直接写入新的 Netty Channel，进入新连接的 `stack` 队列等待 Redis 响应。

- **已超时的命令**：直接丢弃，不发送。

### 常见配置参数（Java / Spring Boot）

#### 断线重连参数

可以通过 `ClientOptions` 调整重连与超时行为：

```java
ClientOptions clientOptions = ClientOptions.builder()
        // 1. 是否开启自动重连（默认 true）
        .autoReconnect(true)
        // 2. 断线期间的命令处理策略（默认 DEFAULT，高并发下建议考虑 REJECT_COMMANDS 防止内存积压）
        .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS)
        // 3. 断线缓冲队列最大容量（默认 Integer.MAX_VALUE，生产环境建议限制以防 OOM）
        .requestQueueSize(1000)
        .build();
```

#### TCP探活参数(操作系统层面)

（TCP Keep-Alive）的核心作用是在连接空闲时，由操作系统底层定期发送空探测包，用来保活长连接并及时清理已经失效的“僵尸连接”。对应Lettuce的`ClientOptions`中的`keepAliveOptions`参数。

在 Java 应用与 Redis 的通信中，它主要解决以下三个实际问题：

1. 防止中间网络设备静默断开连接（最核心作用）

- **场景痛点**：在云环境、K8s 或跨机房部署时，应用和 Redis 之间通常会经过防火墙、NAT 网关或负载均衡（如 SLB/NLB）。这些设备为了节省资源，会清理长时间没有数据交互的空闲 TCP 连接，且**不会通知**客户端和 Redis 服务端。
- **解决方案**：开启 `KeepAliveOptions` 后，当连接空闲达到 `idle` 时间（例如 30 秒），操作系统会自动发送一个极小的 TCP Keep-Alive 探测包。中间设备看到有流量经过，就会刷新该连接的超时计时器，从而维持连接不断开。

2. 提前发现“死连接”，避免业务请求卡死

- **场景痛点**：如果 Redis 节点突然断电、网线被拔或发生网络黑洞，TCP 的四次挥手无法正常完成。没有开启 Keep-Alive 时，Lettuce 连接池会一直认为这条连接是健康的。直到某个业务请求正好复用了这条连接并发送命令，才会一直等到触发命令超时（`RedisCommandTimeoutException`），导致接口响应慢或报错。
- **解决方案**：开启后，如果连续发送 `count` 次（例如 3 次）探测包，每次间隔 `interval`（例如 10 秒）都没有收到 Redis 服务器的 ACK 响应，操作系统内核就会直接判定该 TCP 连接已死亡并关闭它。Lettuce 收到连接关闭事件后，会自动将其剔除并重连，**把故障发现提前到业务请求到来之前**。

#### TcpUserTimeout参数(操作系统层面)

**KeepAlive** 管的是**连接空闲时没发数据时定时探活，防止防火墙掐断连接，以及清理僵尸连接**

而`TcpUserTimeout`管的是**发送数据时如果在指定时间内没有收到对方(redis服务端)的 TCP ACK 确认，内核会直接强制断开连接，避免遇到网络黑洞时苦等操作系统默认的 15 分钟重传。**对应的是`ClientOptions`中的`tcpUserTimeoutOptions`参数。

#### KeepAlive和TcpUserTimeout如何配置

参考redis集群模式搭建与spring boot集成一文

#### 总结

`keepAlive`以及`tcpUserTimeout`最终服务于看门狗机制。`KeepAliveOptions` 和 `TcpUserTimeoutOptions` 负责“发现死亡”，而 `ConnectionWatchdog` 负责“复活重建”。

在 Lettuce 的连接生命周期中，它们分别扮演了“侦察兵”和“救援队”的角色：

**第一道防线（空闲侦察兵）：`KeepAliveOptions`**
- **何时工作：** 连接空闲、没有任何 Redis 命令读写时。
- **触发动作：** 定时发送 TCP 空探测包。如果连续多次（`count`）没收到回复，操作系统内核会直接关闭这个底层 Socket，并向 Netty 抛出连接断开事件（`channelInactive`）。

**第二道防线（发包侦察兵）：`TcpUserTimeoutOptions`**
- **何时工作：** 正在向 Redis 发送命令数据包，等待对方确认（ACK）时。
- **触发动作：** 如果遇到网络黑洞或对方突然断电，在 `tcpUserTimeout` 时间内没收到 ACK，内核不再傻等默认的 15 分钟重传，而是直接强制销毁 Socket，同样向 Netty 抛出 `channelInactive` 事件。

**最终执行者（自动救援队）：`ConnectionWatchdog`（看门狗）**

- **何时工作：** 一旦监听到 Netty 底层传来 `channelInactive` 事件（且确认不是用户主动调用 `close()` 关闭的）。
- **触发动作：** 立即接管，按照指数退避算法（例如 1ms、2ms、4ms……）自动发起重连，并在连接恢复后重新绑定上下文，**让上层业务代码无感知地恢复正常**。
- `ConnectionWatchdog` 本身**不会主动去探测**网络通不通，它只能被动等待操作系统通知它“连接断了”。

### 生产环境常见问题与排查点

| 问题现象                                      | 常见原因                                                     | 解决方案                                                     |
| --------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **偶发 `RedisCommandTimeoutException`**       | 云厂商负载均衡（SLB/NLB）或防火墙静默丢弃了长时间空闲的 TCP 连接，客户端未收到 FIN/RST 包，直到发请求才发现连接已死。 | 开启  `KeepAlive`以及`tcpUserTimeout`                        |
| **Redis 故障期间应用内存飙升（OOM）**         | 默认 `requestQueueSize` 极大且 `disconnectedBehavior` 为缓冲模式，高并发下大量待重试请求堆积在内存中。 | 调小 `requestQueueSize`，或将 `disconnectedBehavior` 设为 `REJECT_COMMANDS` 实现快速失败与熔断。 |
| **Redis Cluster 主从切换后报 `MOVED` 或超时** | 集群拓扑发生变更，但客户端未及时感知新主节点。               | 显式开启 `ClusterTopologyRefreshOptions`（启用定期刷新 + 自适应事件刷新，如遇到 `MOVED_REDIRECT` 触发刷新）。 |