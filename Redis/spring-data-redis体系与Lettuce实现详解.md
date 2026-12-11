> 基于 spring-data-redis 3.5.x、Lettuce 6.x 与 Spring Boot 3.x

### 一、体系总览

spring-data-redis 的目标是把不同 Redis 驱动（Lettuce、Jedis）的差异，屏蔽在 `RedisConnection` 这一层之后，向上暴露统一的 `RedisTemplate` 和 Repository 编程模型。一次调用的分层大致是：

```text
业务代码
  ├─ RedisTemplate / StringRedisTemplate / ReactiveRedisTemplate
  │     └─ RedisConnection（统一命令 API + 异常转换）
  │           └─ RedisConnectionFactory（LettuceConnectionFactory / JedisConnectionFactory）
  │                 └─ Lettuce 客户端
  │                       ├─ RedisClient / RedisClusterClient      重资源，持有 EventLoop
  │                       ├─ LettuceConnectionProvider              原生连接从哪里来（可包连接池）
  │                       └─ StatefulRedisConnection(Cluster)       真正和 Redis 通信的原生连接
  └─ RedisConnectionUtils（连接的获取、绑定、事务、释放）
```

配置侧则是两个互不干扰的部分：

* `RedisConfiguration`：连**哪里**（host/port、密码、db、sentinel、cluster 节点）；
* `LettuceClientConfiguration`：**怎么连**（SSL、ClientOptions、超时、ReadFrom、连接池）。

先给一张速查表，后文逐个展开：

| 类 | 层次 | 生命周期 | 线程安全 |
| --- | --- | --- | --- |
| `RedisTemplate` | 操作门面 | 单例，应用生命周期 | 是（配置完成后） |
| `RedisConnection`（`LettuceConnection`/`LettuceClusterConnection`） | 命令 API | 一次操作 / 一个回调 / 一个事务 | **否** |
| `RedisConnectionUtils` | 连接绑定工具 | 静态工具类 | 是（借助 ThreadLocal） |
| `RedisConnectionFactory` | 连接工厂 | 单例 | 是 |
| `RedisConfiguration` | 连接目标配置 | 启动前配置，运行时只读 | 只读使用 |
| `LettuceClientConfiguration` | 客户端行为配置 | 启动前配置，不可变 | 是（不可变对象） |
| `LettuceConnectionProvider` | 原生连接供给 | 单例 | 是 |
| `RedisClient` / `RedisClusterClient` | Lettuce 客户端 | 单例，重资源 | 是 |
| `StatefulRedisConnection(Cluster)` | Lettuce 原生连接 | 共享连接长期存活，专用连接一次操作 | 是（多路复用） |

### 二、常用类详解

#### 2.1 RedisTemplate

**职责**：命令门面。负责序列化/反序列化、把对象转换为 `byte[]`、并托管 `RedisConnection` 的获取与释放。`StringRedisTemplate` 只是预置了 String 序列化器。

核心是 `execute(RedisCallback)` 这个模板方法：

```java
RedisConnection conn = RedisConnectionUtils.getConnection(factory, transactionSupport);
try {
    RedisConnection connToUse = preProcessConnection(conn, existingConnection);
    RedisConnection connToExpose = exposeConnection ? connToUse : createRedisConnectionProxy(connToUse);
    T result = action.doInRedis(connToExpose);
    return postProcessResult(result, connToUse, existingConnection);
} finally {
    RedisConnectionUtils.releaseConnection(conn, factory);
}
```

`opsForValue()`、`opsForList()` 等返回的操作对象内部其实也是调用 `execute(...)`，所以它们和模板共享同一套连接管理逻辑。

**线程安全**：javadoc 写得很明确——"Once configured, this class is thread-safe."。原因有两个：

* 模板本身没有随请求变化的状态，连接是每次调用现取现还；
* `ValueOperations`、`ListOperations` 等操作对象只持有一个 template 引用，本身无状态，可以跨线程复用（甚至可以缓存成字段）。

但要注意：

* 线程安全的前提是配置不变：运行期调用 `setConnectionFactory`、`setKeySerializer` 这类 setter 属于配置变更，不是线程安全的；
* 配置的序列化器必须线程安全（Spring 内置的 `StringRedisSerializer`、`GenericJackson2JsonRedisSerializer` 等都满足）；
* `execute(SessionCallback)` 会把连接绑定到当前线程（ThreadLocal），回调里的 `RedisOperations` 不要传递给其他线程。

另外，默认 `enableTransactionSupport = false`：即使外面有 `@Transactional`，Redis 命令也是每条独立连接、自动提交。要参与 Spring 事务管理必须显式打开（SDR 4.0 中改为 `setTransactionSupport(TransactionSupport)`）。

#### 2.2 RedisConnection

**职责**：屏蔽驱动的命令抽象。`RedisStringCommands`、`RedisListCommands` 等接口按 Redis 命令分组，实现类负责把驱动异常转换成 Spring 的 `DataAccessException`。

常用实现：

* `LettuceConnection`：单机、哨兵、静态主从；
* `LettuceClusterConnection`：集群，额外实现 `RedisClusterConnection`（cluster 相关命令）；
* `JedisConnection`：Jedis 驱动。

**线程安全：否。** javadoc 原文："Redis connections, unlike perhaps their underlying native connection are not Thread-safe and should not be shared across multiple threads, concurrently or simultaneously." 这一句非常关键：**包装连接不安全，但底层的原生连接是安全的**。安全边界在 `LettuceConnection` 这一层。

**生命周期**：一次 `RedisTemplate` 调用（或一个 `SessionCallback`/事务范围）。`LettuceConnectionFactory#getConnection()` 每次都 `new` 一个新的包装对象，开销很小。

`LettuceConnection` 内部结构可以简化为：

```text
LettuceClusterConnection
  ├─ asyncSharedConnection    共享原生连接（可能为 null）
  ├─ asyncDedicatedConnection 懒加载的专用原生连接（阻塞/事务/pipeline 时创建）
  └─ connectionProvider       借/还原生连接的地方
```

命令最终落到哪条原生连接，由 `getAsyncConnection()` 决定，这是第三部分的主线。

还有一层细节：callback 里拿到的往往是 `RedisConnectionProxy`（JDK 动态代理），它用来判断"当前连接是不是事务绑定连接"，以及事务中把读命令分流到新连接（`ConnectionSplittingInterceptor`）。

#### 2.3 RedisConnectionUtils

**职责**：连接获取、线程绑定、事务参与、释放。所有方法都是静态的。

它维护的是 Spring 的 `TransactionSynchronizationManager` 资源：以 `RedisConnectionFactory` 为 key，把 `RedisConnectionHolder`（持有连接 + 引用计数 + 事务标记）绑定到当前线程。

常用 API：

| 方法 | 作用 |
| --- | --- |
| `getConnection(factory, transactionSupport)` | 取当前线程可用的连接，没有就新建 |
| `doGetConnection(factory, allowCreate, bind, support)` | 完整版，控制是否允许创建、是否绑定 |
| `bindConnection(factory, transactionSupport)` | 取连接并绑定到线程（`SessionCallback` 用） |
| `unbindConnection(factory)` | 解绑，引用计数归零时关闭连接 |
| `releaseConnection(conn, factory)` | "用完"：绑定连接只减引用，未绑定连接直接关闭 |
| `isConnectionTransactional(conn, factory)` | 判断连接是否绑定在当前事务上 |

几个关键行为：

* **引用计数**：holder 的 `requested()/released()` 支持嵌套。`SessionCallback` 里连续调用多个 `opsForXxx()`，只有第一次真正借连接，最后一次才释放；
* **事务活跃时不关连接**：`releaseConnection` 发现有 holder 且 `isTransactionActive()`，只做 `released()`，连接等事务结束由 `RedisTransactionSynchronizer` 统一 `exec()/discard()` 并关闭；
* **三种事务语义**：3.x 里是 boolean（`false` 等价于不参与，`true` 等价于 `SYNCHRONIZED`：复用绑定连接，必要时自动 `MULTI`）。4.0 改成 `TransactionSupport` 枚举（`SYNCHRONIZED`/`SUPPORTS`/`DISABLED`）；
* **只读与非只读事务**：只读事务不 `MULTI`；非只读事务会给连接套一层 `ConnectionSplittingInterceptor` 代理，写命令走事务连接排队，读命令另开连接执行，避免读被 `MULTI` 的排队状态影响。

**线程安全**：工具本身无状态，绑定信息在 ThreadLocal 里，所以是线程安全的；但也意味着绑定只对当前线程可见，跨线程复用同一个 `SessionCallback` 里的连接是错的。

#### 2.4 RedisConnectionFactory 与 LettuceConnectionFactory

`RedisConnectionFactory` 是接口，javadoc 第一句就是 "Thread-safe factory of Redis connections."。它负责按配置创建 `RedisConnection`，同时也是一个 `PersistenceExceptionTranslator`；响应式场景对应 `ReactiveRedisConnectionFactory`，`LettuceConnectionFactory` 同时实现了两者。

`LettuceConnectionFactory` 是最常用的实现，它同时扮演三个角色：

1. **配置持有者**：`RedisConfiguration`（连哪）+ `LettuceClientConfiguration`（怎么连）；
2. **Lettuce 客户端生命周期管理者**：实现 `InitializingBean`、`DisposableBean`、`SmartLifecycle`；
3. **包装连接的工厂**：每次 `getConnection()` 新建一个 `LettuceConnection`/`LettuceClusterConnection`。

启动过程（`start()`，默认在 `afterPropertiesSet()` 中触发）：

```text
start()
  ├─ createClient()
  │    ├─ cluster  → RedisClusterClient.create(initialUris) + setOptions(ClusterClientOptions)
  │    └─ 单机/哨兵 → RedisClient.create(RedisURI) + setOptions(ClientOptions)
  ├─ createConnectionProvider(client, CODEC)
  │    ├─ StandaloneConnectionProvider / ClusterConnectionProvider
  │    └─ 若 clientConfiguration 是 LettucePoolingClientConfiguration
  │         → LettucePoolingConnectionProvider 包一层
  └─ new ExceptionTranslatingConnectionProvider(...)  再包一层，统一转异常
```

注意：`start()` 只创建 client 和 provider，**不会建立任何 Redis 连接**；共享连接是首次执行命令时懒加载的（`eagerInitialization` 默认 `false`）。

几个关键开关：

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `shareNativeConnection` | `true` | 普通命令共用一条原生连接 |
| `eagerInitialization` | `false` | 启动时是否预建共享连接 |
| `validateConnection` | `false` | 每次取连接是否校验共享连接可用 |

`getConnection()` 的核心逻辑（集群）：

```java
public RedisConnection getConnection() {
    return getClusterConnection();               // 单机则是 doCreateLettuceConnection(...)
}
public RedisClusterConnection getClusterConnection() {
    StatefulRedisClusterConnection<byte[], byte[]> shared = getSharedClusterConnection();
    return doCreateLettuceClusterConnection(shared, connectionProvider, topologyProvider,
            clusterCommandExecutor, clientConfiguration.getCommandTimeout());
}
```

`getSharedClusterConnection()` 在 `shareNativeConnection=false` 时返回 `null`，这正是"每条命令都走池"的实现方式。

一个工程上的注意点：一个应用只应存在一个工厂 Bean。每多创建一个 `LettuceConnectionFactory`，就多一套 `RedisClient`、一套线程池、一套连接池。

#### 2.5 RedisConfiguration

**职责**：描述"连到哪里"。它是一个标记接口，配合一组能力接口（`WithHostAndPort`、`WithPassword`、`WithDatabaseIndex`、`WithDomainSocket`、`ClusterConfiguration` 等）来避免为每种部署模式设计一个巨大的配置类。

常用实现：

| 实现 | 场景 | 关键内容 |
| --- | --- | --- |
| `RedisStandaloneConfiguration` | 单机 | host、port、db、密码 |
| `RedisSentinelConfiguration` | 哨兵 | master 名称、sentinel 节点列表、密码 |
| `RedisClusterConfiguration` | 集群 | 种子节点、maxRedirects、密码 |
| `RedisSocketConfiguration` | Unix Domain Socket | socket 路径、db |
| `RedisStaticMasterReplicaConfiguration` | 静态主从 | 主从节点列表 |

这些类只是 POJO。工厂启动时读取它们构建 `RedisURI` 和客户端，运行期再改不会生效。`RedisConnectionFactory` 的 `getConnection()` 里会用到 db index；集群模式固定 db0，`SELECT` 不可用。

#### 2.6 LettuceClientConfiguration

**职责**：描述"客户端怎么工作"，对应 Lettuce 的 `ClientOptions`/`ClientResources`/`RedisURI` 等设置。接口只有 getter，用 builder 构造，构造完即不可变：

* `isUseSsl()` / `getVerifyMode()` / `isStartTls()`；
* `getClientOptions()`：Lettuce 的 `ClientOptions`（超时、重连、拓扑刷新、编码等）；
* `getClientResources()`：共享的 Netty `EventLoopGroup`、线程池等；
* `getCommandTimeout()`：命令超时，最终传给 `LettuceConnection` 用于 `await`；
* `getReadFrom()`：主从/集群的读策略；
* `getClientName()`：`CLIENT SETNAME`。

`LettucePoolingClientConfiguration` 是它的子接口，额外携带一个 `GenericObjectPoolConfig`。**它出现与否，就是"是否开启 commons-pool2 连接池"的标志**：`LettuceConnectionFactory#createConnectionProvider` 里判断 `clientConfiguration instanceof LettucePoolingClientConfiguration`，决定是否包 `LettucePoolingConnectionProvider`。

Spring Boot 的装配链路是：`RedisProperties` → `LettuceConnectionConfiguration#getLettuceClientConfiguration` → `LettucePoolingClientConfiguration.builder().poolConfig(...)` 或 `LettuceClientConfiguration.builder()` → `LettuceConnectionFactory`。所以 `spring.data.redis.lettuce.pool.enabled=true`（或 classpath 上有 `commons-pool2`）时才会出现池。

扩展点：`LettuceClientConfigurationBuilderCustomizer` 和 `LettuceClientOptionsBuilderCustomizer`，前者改配置，后者改 `ClientOptions`。

#### 2.7 LettuceConnectionProvider

**职责**：抽象"如何拿到一条原生连接、用完后怎么还"。这是理解连接池作用范围的关键类。

```java
public interface LettuceConnectionProvider {
    // 取连接；连接类型决定要哪种原生连接（普通/pub-sub/集群）
    <T extends StatefulConnection<?, ?>> T getConnection(Class<T> connectionType);
    CompletionStage<T> getConnectionAsync(Class<T> connectionType);

    // 默认实现是关闭连接；连接池实现会覆盖为归还
    default void release(StatefulConnection<?, ?> connection) {
        LettuceFutureUtils.join(releaseAsync(connection));
    }
    default CompletableFuture<Void> releaseAsync(StatefulConnection<?, ?> connection) {
        return connection.closeAsync();
    }
}
```

三个实现：

| 实现 | 行为 |
| --- | --- |
| `StandaloneConnectionProvider` | `RedisClient.connect(codec)` / `connectPubSub(codec)`，适用于单机以及哨兵模式 |
| `ClusterConnectionProvider` | `RedisClusterClient.connectAsync(codec)` / `connectPubSubAsync(codec)`，首次还会初始化 `Partitions`，适用于集群模式 |
| `LettucePoolingConnectionProvider` | 装饰器：把上面两种包进 commons-pool2，按连接类型分池，`release` 变成 `pool.returnObject` |

`LettucePoolingConnectionProvider` 的池是 `Map<Class<?>, GenericObjectPool<StatefulConnection<?, ?>>>`：普通连接、pub/sub、集群级连接各用各的池，各自套用同一份 `poolConfig`。

需要强调的是：**只有需要"专用连接"的路径才会调用 `getConnection`**（共享连接只在首次调用一次）。`release` 的语义也因实现而异：无池时关闭连接，有池时归还。第三部分会反复用到这个类。

#### 2.8 RedisClient 与 RedisClusterClient

Lettuce中的类，单机模式和哨兵模式使用`RedisClient`，集群模式使用`RedisClusterClient`。

**职责**：Lettuce 的客户端门面。它们持有 `ClientResources`（Netty EventLoopGroup、计算线程池、DNS 解析、命令延迟统计等），是"重资源"。

**线程安全：是。** javadoc 原文："A scalable and thread-safe Redis client ... Multiple threads may share one connection if they avoid blocking and transactional operations such as BLPOP and MULTI/EXEC."

生命周期上，它们由 `LettuceConnectionFactory` 创建并随工厂销毁，业务代码不应自己 `RedisClient.create(...)`（除非不用 Spring 管理）。

`RedisClusterClient` 额外维护：

* `Partitions`：slot → 节点映射，`getPartitions()` 在首次连接或拓扑刷新后更新；
* 拓扑刷新：周期刷新、自适应刷新（MOVED/ASK 等触发）；
* `connect/connectAsync`：每次返回一个新的 `StatefulRedisClusterConnection`，连接内部再按节点建物理连接。

#### 2.9 StatefulRedisConnection 与 StatefulRedisClusterConnection

Lettuce中的类，单机模式和哨兵模式使用`StatefulRedisConnection`发送命令，集群模式则使用`StatefulRedisClusterConnection`发送命令。通过`RedisClient`或者`RedisClusterClient`来获取。

**职责**：Lettuce 的原生连接，真正承载命令和响应。

**线程安全：是，且是多路复用的。** `StatefulRedisConnection` 的 javadoc："A thread-safe connection to a redis server. Multiple threads may share one StatefulRedisConnection."。注意这个"可以共享"有前提（见 `RedisClient` 的说明）：**避开阻塞命令和事务命令**。

* `sync()`/`async()`/`reactive()` 只是同一连接的不同 API 视图，不会新建连接；
* `StatefulRedisClusterConnection` 提供 `getConnection(host, port)`/`getConnection(nodeId)`，可按节点取物理连接；内部由 `PooledClusterConnectionProvider` 按 (intent, node) 缓存，集群里每条逻辑连接对每个节点通常只有一条物理连接；
* 命令路由由写端（`ClusterDistributionChannelWriter`）完成：取第一个 key 计算 slot，查 `Partitions` 得到节点，再从连接缓存拿该节点的连接发送。

Spring Data Redis 里所谓的"shared connection"，就是工厂持有的一个 `StatefulRedisConnection`/`StatefulRedisClusterConnection` 实例：它不属于任何一个 `LettuceConnection`，`LettuceConnection.close()` 不会关闭它。

### 三、命令执行链路

下面按"普通命令、阻塞命令、事务命令"三类，分别看无池和有池时，连接从哪里来、又在哪里释放。

#### 3.1 三个层次先分清

| 层次 | 对象 | 生命周期 | 谁创建 |
| --- | --- | --- | --- |
| 模板层 | `RedisTemplate`（单例） | 应用生命周期 | Spring |
| 包装连接 | `LettuceConnection`/`LettuceClusterConnection` | 一次操作 / 一个回调 / 一个事务 | `RedisConnectionFactory#getConnection()` |
| 原生连接 | `StatefulRedisConnection(Cluster)` | 共享连接长期；专用连接一次操作 | `LettuceConnectionProvider` |

**是否走连接池，只影响第三层**。`RedisTemplate` 和 `RedisConnection` 的行为在有无池时完全一样。

为了便于对照，下面以集群 + Spring Boot 自动装配的 `LettuceConnectionFactory` 为例，单机或者哨兵路径只是把 `LettuceClusterConnection` 换成 `LettuceConnection`、`ClusterConnectionProvider` 换成 `StandaloneConnectionProvider`。

#### 3.2 普通命令（GET）

`redisTemplate.opsForValue().get("k")` 展开：

```text
DefaultValueOperations.get
  └─ RedisTemplate.execute(RedisCallback)
       ├─ RedisConnectionUtils.getConnection(factory, transactionSupport)   ① 拿包装连接
       │     └─ LettuceConnectionFactory#getClusterConnection()
       │           ├─ SharedConnection#getConnection()                ② 首次借共享连接
       │           │     └─ connectionProvider.getConnection(StatefulConnection.class)
       │           └─ new LettuceClusterConnection(shared, provider, topologyProvider, executor, timeout)
       ├─ LettuceConnection#get
       │     └─ LettuceConnection#invoke() → getAsyncConnection()     ③ 选原生连接
       │           └─ sharedConnection.async()
       │                 └─ ClusterDistributionChannelWriter#write    ④ 算 slot、选节点、发命令
       └─ RedisConnectionUtils.releaseConnection(conn, factory)      ⑤ 释放包装连接
             └─ LettuceConnection#close() → reset()
```

**② 首次拿共享连接**

`LettuceConnectionFactory` 内部有一个 `SharedConnection`，第一次调用时：

1. `connectionProvider.getConnection(StatefulConnection.class)`；
2. 无池：`ClusterConnectionProvider` 先 `client.getPartitions()` 初始化拓扑，再 `client.connectAsync(codec)` 创建 `StatefulRedisClusterConnection`；
3. 有池：上面这步被 `LettucePoolingConnectionProvider` 包成 `pool.borrowObject()`，借到后放进 `SharedConnection` 缓存；
4. 之后所有普通命令复用这条连接，直到 `LettuceConnectionFactory#destroy()`。

**③ 选原生连接**

`LettuceConnection#getAsyncConnection()` 的逻辑是：

```java
if (isQueueing() || isPipelined()) {
    return getAsyncDedicatedConnection();      // 事务/pipeline：专用连接
}
if (asyncSharedConnection != null) {
    return asyncSharedConnection.async();      // 普通命令：共享连接
}
return getAsyncDedicatedConnection();          // 没有共享连接（shareNativeConnection=false）
```

普通 GET 既不 queueing 也不 pipelined，`asyncSharedConnection` 不为 null，所以走共享连接。

**④ 发命令**

Lettuce 的 `ClusterDistributionChannelWriter#write` 取命令的第一个 key：

* 计算 `slot = CRC16(key) & 16383`；
* 从 `Partitions` 找负责该 slot 的节点；
* `PooledClusterConnectionProvider#getConnectionAsync(intent, slot)` 拿到该节点的物理连接（首次访问才建立），写入 Netty channel；
* 无 key 的命令（`PING`、`INFO` 等）走默认连接（通常是种子节点之一）；事务中的 `MULTI`/`EXEC` 也没有 key，同样由专用连接发到默认节点。

**⑤ 释放**

`releaseConnection` 发现当前线程没有绑定 holder，于是 `doCloseConnection(conn)`：

* `LettuceConnection#close()` → `reset()`；
* `reset()` 只处理 `asyncDedicatedConnection` 和订阅：普通命令从未创建专用连接，所以**什么也不释放**；
* 共享连接原封不动。

**有池时的差别**：普通命令仍然是"首次借一条、之后一直用"，不是每条命令借还。池被共享连接长期占掉一个名额。

**`shareNativeConnection=false` 时**：工厂返回的连接不带共享连接，`getAsyncConnection()` 会走 `getAsyncDedicatedConnection()`，即每次操作从池借一条、`close()` 时归还（无池则新建/关闭）。这才是"普通命令也走池"的唯一配置方式。

#### 3.3 阻塞命令（BLPOP）

`redisTemplate.opsForList().leftPop("k", 30, TimeUnit.SECONDS)` 会走到：

```java
// DefaultListOperations#leftPop(key, timeout, unit)
List<byte[]> lPop = connection.bLPop(tm, rawKey);

// LettuceListCommands#bLPop
return connection.invoke(connection.getAsyncDedicatedConnection())
        .from(RedisListAsyncCommands::blpop, timeout, keys)
        .get(LettuceListCommands::toBytesList);
```

与普通命令的差别就在 `getAsyncDedicatedConnection()`：

1. `LettuceConnection#getOrCreateDedicatedConnection()` 懒创建；
2. `doGetAsyncDedicatedConnection()` → `connectionProvider.getConnection(StatefulConnection.class)`；
3. **无池**：`ClusterConnectionProvider` 调用 `RedisClusterClient.connectAsync()`，新建一条集群连接（内部只对实际访问到的节点建物理连接），由当前 `LettuceConnection` 持有；
4. **有池**：`LettucePoolingConnectionProvider#getConnection` → `pool.borrowObject()`，可能复用之前归还的连接；
5. 命令同步等待结果，等待时间受 `LettuceConnection` 的命令超时限制（来自 `LettuceClientConfiguration#getCommandTimeout`，即 `spring.data.redis.timeout`）；
6. `RedisTemplate` 的 finally 调用 `releaseConnection` → `LettuceConnection#close()` → `reset()` → `connectionProvider.release(connection)`：无池则 `closeAsync()`，有池则 `returnObject`。

由此得到几条结论：

* 每个并发阻塞调用独占一条专用连接，直到命令返回、连接关闭；
* 连接池的容量下限由"并发阻塞操作数"决定，和普通命令的 QPS 无关；
* 阻塞时长必须小于命令超时，否则先收到 `RedisCommandTimeoutException`；
* 用 `connection.execute("BLPOP", ...)` 绕过上述 API 时，走的是 `invoke()` → 共享连接，**不会**借用专用连接。Redis 对单条连接按序处理，阻塞期间共享连接上的其他命令都会排队；这种情况下"配置了连接池"并不能救场。

类似的专用连接命令还有 `bRPop`、`bRPopLPush`、`bZPopMin`、`bZPopMax`、带 `block(...)` 的 `xRead`/`xReadGroup`。

#### 3.4 事务命令（MULTI/EXEC/WATCH）

事务的核心诉求是：`WATCH`、`MULTI`、若干写命令、`EXEC` 必须落在**同一条原生连接**上。Spring Data Redis 提供了两种方式。

**方式 A：`SessionCallback` 手动管理**

```java
redisTemplate.execute(new SessionCallback<List<Object>>() {
    @Override
    public List<Object> execute(RedisOperations operations) {
        operations.multi();
        operations.opsForValue().set("k1", "v1");
        operations.opsForValue().set("k2", "v2");
        return operations.exec();
    }
});
```

链路：

1. `RedisTemplate#execute(SessionCallback)` 先 `RedisConnectionUtils.bindConnection(factory, transactionSupport)`：
   * `getConnection` 取到一个新的包装连接；
   * `TransactionSynchronizationManager.bindResource(factory, holder)` 绑定到当前线程；
2. 回调里的每次 `operations.xxx()` 仍然进入 `RedisTemplate#execute(RedisCallback)`，但 `getConnection` 发现当前线程已有 holder，直接复用**同一个** `LettuceConnection`，并 `requested()` 增加引用计数；
3. `operations.multi()` → `LettuceConnection#multi()`：`isMulti = true`，并调用 `getDedicatedRedisCommands().multi()`——注意，**专用连接是在这里才创建/借用的**；
4. 后续命令因为 `isQueueing()` 为 true，全部走这条专用连接，响应先攒在 `txResults`；
5. `operations.exec()` → `getDedicatedRedisCommands().exec()`，按 `txResults` 的顺序还原结果；
6. `unbindConnection` → 引用计数归零 → `doCloseConnection` → `close()` → `reset()` → `release` 专用连接（有池则归还，无池则关闭）。

**有池/无池的差别只在第 3 步取连接和第 6 步还连接**，其余流程完全一致。

**方式 B：`@Transactional` + 事务支持开关**

```java
@Bean
public StringRedisTemplate redisTemplate(RedisConnectionFactory factory) {
    StringRedisTemplate template = new StringRedisTemplate(factory);
    template.setEnableTransactionSupport(true);   // SDR 4.0: setTransactionSupport(TransactionSupport.SYNCHRONIZED)
    return template;
}
```

打开后，`RedisConnectionUtils#doGetConnection` 检测到 `TransactionSynchronizationManager.isActualTransactionActive()`，会：

1. 取连接并绑定到线程；
2. 非只读事务自动 `connection.multi()`；
3. 注册 `RedisTransactionSynchronizer`；
4. 事务提交时执行 `connection.exec()`，回滚时执行 `discard()`，然后关闭连接、解绑；
5. 只读事务不 `MULTI`；非只读事务会通过 `ConnectionSplittingInterceptor` 把读命令分流到新连接，写命令留在排队连接上。

**WATCH 的注意点**：`connection.watch(keys)` 同样走专用连接。所以 `WATCH` 必须在与 `MULTI/EXEC` 相同的 `SessionCallback` 内执行，否则用的是另一条连接，乐观锁形同虚设。

**集群限制**：Lettuce 的 `RedisClusterClient` javadoc 明确说明，`MULTI`/`EXEC`/`DISCARD` 没有 key，无法定位到具体节点，不建议在集群连接上使用事务命令。实践中，集群事务只有在所有 key 落在同一节点（同一 slot，用 hash tag 保证）时才有意义，跨节点事务不被支持。

**pipeline 对照**：`executePipelined` 与事务类似——`bindConnection` + `openPipeline()`，而 `openPipeline()` 里立即 `getOrCreateDedicatedConnection()` 创建专用连接；`closePipeline()` 一次性等待所有结果；`unbindConnection` 时归还。区别只是没有 `MULTI/EXEC` 的原子语义。

#### 3.5 释放路径汇总

| 场景 | 使用的原生连接 | 释放时机 | 有池时 |
| --- | --- | --- | --- |
| 普通命令 + 共享连接（默认） | 共享连接 | 应用关闭（`factory.destroy()`） | 首次借出，长期占用 |
| 普通命令 + `shareNativeConnection=false` | 每次操作一条 | `LettuceConnection#close()` | 每次借还 |
| 阻塞命令（BLPOP 等） | 专用连接 | `close()` | 借还 |
| `SessionCallback` + MULTI | 专用连接 | 引用计数归零后 `close()` | 借还 |
| `@Transactional` + 事务支持 | 专用连接（绑定事务） | 事务完成后 `close()` | 借还 |
| `executePipelined` | 专用连接 | 解绑后 `close()` | 借还 |
| pub/sub 订阅 | 专用 pub/sub 连接 | 取消订阅/关闭 | 独立池 |
| 集群级命令（`keys()`、`flushDb()`） | `ClusterCommandExecutor` 的连接 | 执行完 `release` | 独立池 |

#### 3.6 几个容易踩的坑

* **`LettuceConnection` 不是线程安全的**：不要把它存成字段、不要跨线程传递。需要"一直用一条连接"的场景，应该用 `RedisTemplate`，它内部已经处理好了。
* **共享连接下 `select(db)` 会直接抛异常**：`LettuceConnection#select` 检测到 `asyncSharedConnection != null` 时抛出 `InvalidDataAccessApiUsageException`，提示用多个 `ConnectionFactory` 处理多库。
* **事务里混用模板调用**：`multi()` 之后，所有命令必须通过同一条绑定连接发出。若在 `SessionCallback` 之外另起一次 `redisTemplate.opsForValue().set(...)`（未绑定），命令会落到另一条连接，事务语义被破坏。
* **命令超时要大于阻塞时长**：`BLPOP`/`BRPOP` 的等待时间受 `spring.data.redis.timeout` 限制。
* **集群事务需要 hash tag**：`user:{1001}:name`、`user:{1001}:age` 才能落在同一个 slot。
* **连接数要按"专用连接"估算**：普通命令只占共享连接；真正的连接数 ≈ 节点数 × (1 条共享 + 并发阻塞/事务数)，再乘实例数。
* **工厂只能有一个**：多个 `LettuceConnectionFactory` 会带来多套客户端、EventLoop 和连接池，容易把连接数放大数倍。
