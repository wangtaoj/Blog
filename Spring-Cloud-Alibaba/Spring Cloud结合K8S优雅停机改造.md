## 改造前

### 相关组件与默认行为

默认情况下，服务注册和注销由 Spring Cloud Commons 的 `AbstractAutoServiceRegistration` 负责，Nacos 场景下具体实现是 `NacosAutoServiceRegistration`：

- **注册**：监听 `WebServerInitializedEvent`，Web 容器一启动就注册到 Nacos。
- **注销**：没有实现 `Lifecycle`/`SmartLifecycle`，只在 `@PreDestroy destroy()` 中调用 `stop()` 注销。
- **就绪状态**：由 Spring Boot 维护。应用初始为 `REFUSING_TRAFFIC`，`ApplicationReadyEvent` 发布完成后才切换为 `ACCEPTING_TRAFFIC`。
- **存活状态**：`ApplicationStartedEvent` 之后为 `CORRECT`。

K8s 探针通常配置为：

应用配置

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      probes:
        enabled: true
```

k8s编排配置

```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 10
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 5
  failureThreshold: 3
```

- `/actuator/health/liveness`：对应 `LivenessState`，进程正常即为 `UP`。
- `/actuator/health/readiness`：对应 `ReadinessState`，`REFUSING_TRAFFIC` 时返回 `OUT_OF_SERVICE`，`ACCEPTING_TRAFFIC` 时返回 `UP`。

### 启动生命周期

```text
容器刷新
  └─ Web 容器启动，发布 WebServerInitializedEvent
       └─ NacosAutoServiceRegistration 立即注册到 Nacos
            └─ ApplicationStartedEvent
                 └─ liveness = CORRECT，/actuator/health/liveness 变为 UP
                      └─ 执行 ApplicationRunner / 业务预热
                           └─ ApplicationReadyEvent
                                └─ readiness = ACCEPTING_TRAFFIC
                                     └─ /actuator/health/readiness 变为 UP
```

问题在于：

1. **Nacos 注册发生在 `WebServerInitializedEvent`**，此时 `ApplicationRunner`、缓存预热、连接池预热都还没执行。
2. K8s 的 readiness 探针会阻止 K8s Service 把流量转给这个 Pod，但**网关和消费端是通过 Nacos 发现实例的，不看 K8s readiness**。
3. 因此在“已注册 Nacos、但还没就绪”的窗口里，通过 Nacos 路由的请求会进入尚未完成预热的实例，可能出现超时、报错或功能异常。

### 停机生命周期

K8s 删除 Pod 时会发送 `SIGTERM`，同时把它从 Endpoints 中摘除。Spring 容器的关闭流程是：

```text
SIGTERM
  └─ ServletWebServerApplicationContext.doClose()
       ├─ 发布 REFUSING_TRAFFIC
       │    └─ readiness = OUT_OF_SERVICE
       ├─ lifecycleProcessor.onClose()
       │    └─ WebServerGracefulShutdownLifecycle 先执行
       │         └─ Tomcat 停止接收新请求，并排空在途请求
       ├─ 销毁单例 Bean
       │    └─ AbstractAutoServiceRegistration 的 @PreDestroy 执行
       │         └─ 此时才从 Nacos 注销
       └─ 进程退出
```

问题在于：

1. **注销发生在 Web 容器停止并排空之后**。Tomcat 已经不接请求了，Nacos 里的实例还在。
2. 消费端和网关的 Spring Cloud LoadBalancer 会缓存实例列表（默认 TTL 约 35s），即使 Nacos 推送了实例下线，调用方也可能继续从缓存中选择这个实例。
3. 注销后没有任何等待，进程马上退出，调用方连“请求打过来仍然能得到正常响应”的机会都没有，只能看到连接失败或 503。
4. 如果注销失败或进程被强制终止，只能等 Nacos 心跳超时后自动剔除，窗口更长。

可见，K8s readiness 只影响 K8s Service 的流量，控制不了 Nacos 路由；而 Nacos 注销又晚于 Web 容器停止，这就是停机期间出现少量请求失败的原因。

---

## 改造后

### 核心思路

不再修官方自动注册的时机，而是关闭官方装配，由 starter 接管：

- 以最低优先级将 `spring.cloud.service-registry.auto-registration.enabled` 设为 `false`，停用 `NacosAutoServiceRegistration`。
- 自行声明 `NacosRegistration`、`NacosServiceRegistry`。
- 由 `GracefulRegistrationCoordinator` 负责注册和注销：
  - 实现 `SmartLifecycle`，phase 为 `WebServerGracefulShutdownLifecycle.SMART_LIFECYCLE_PHASE + 100`，高于 Boot 优雅停机，保证关闭时先执行自己的 `stop()`。
  - 启动时等 `ApplicationReadyEvent` 再注册。
  - 停机时先注销 Nacos，再等待调用方感知，之后才让 Web 容器优雅停机。
- 只处理主 Web 容器的事件，`serverNamespace = "management"` 的管理容器事件全部忽略，避免 management 容器触发注册或错误地使用端口。
- 不再依赖 `@PreDestroy`，关闭流程只走 `SmartLifecycle.stop()`。

### 启动生命周期

```text
容器刷新
  └─ Web 容器启动，发布 WebServerInitializedEvent
       └─ 只记录端口，不注册 Nacos
            └─ ApplicationStartedEvent
                 └─ liveness = CORRECT，/actuator/health/liveness 变为 UP
                      └─ 执行 ApplicationRunner / 业务预热
                           └─ readiness 仍为 REFUSING_TRAFFIC
                                └─ ApplicationReadyEvent
                                     └─ 同步注册到 Nacos
                                          └─ 事件返回后 readiness = ACCEPTING_TRAFFIC
                                               └─ /actuator/health/readiness 变为 UP
```

关键变化：

- **Nacos 注册晚于所有 `ApplicationRunner` 和业务预热**，注册时服务已经具备处理请求的能力。
- Boot 是在 `ApplicationReadyEvent` 的所有监听器执行完成后才发布 `ACCEPTING_TRAFFIC` 的，所以只要注册放在 `ApplicationReadyEvent` 监听器里，就能保证“注册成功之后才就绪”。
- 注册失败会抛出异常，启动直接失败，readiness 不会变成 `UP`，K8s 会重启容器，不会出现“已就绪但没注册”或“注册了但没准备好”的状态。
- 管理容器的事件被忽略，即使在独立 management 端口下，也不会误用管理端口或提前注册。

### 停机生命周期

```text
SIGTERM
  └─ ServletWebServerApplicationContext.doClose()
       ├─ 发布 REFUSING_TRAFFIC
       │    └─ readiness = OUT_OF_SERVICE
       ├─ lifecycleProcessor.onClose()
       │    ├─ GracefulRegistrationCoordinator.stop()   phase = SMART_LIFECYCLE_PHASE + 100
       │    │    ├─ 从 Nacos 注销实例
       │    │    └─ 等待 drain-wait，期间容器继续正常服务
       │    └─ WebServerGracefulShutdownLifecycle     phase = SMART_LIFECYCLE_PHASE
       │         └─ Tomcat 停止接收新请求，排空在途请求
       ├─ 销毁单例 Bean
       └─ 进程退出
```

关键变化：

- **注销提前到 Web 容器停止之前**。注销时 Tomcat 仍然正常接收和处理请求。
- 注销后等待 `drain-wait`（默认 40s），给消费端和网关的 LoadBalancer 缓存过期的时间。等待期间不拒绝请求，旧缓存选中的请求仍能正常成功，而不是报错。
- 等待结束后才轮到 Boot 的优雅停机生命周期：Tomcat 停止接收新连接，并排空在途请求。
- readiness 不需要在协调器里重复发布，Boot 的 `doClose()` 已经在最前面发布了 `REFUSING_TRAFFIC`。
- liveness 在整个停机过程中保持 `CORRECT`，不会因为正在优雅下线而被 K8s 判定为存活失败。

### K8s 配置

应用配置：

```yaml
server:
  # 开启 Web 容器优雅停机
  shutdown: graceful

spring:
  lifecycle:
    # Web 容器排空在途请求的最长时间
    timeout-per-shutdown-phase: 15s

graceful:
  shutdown:
    # 从 Nacos 注销后继续服务的时间，需覆盖调用方 LoadBalancer 缓存 TTL
    drain-wait: 40s

management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      probes:
        enabled: true
```

Deployment 配置：

```yaml
spec:
  template:
    spec:
      # 必须覆盖 drain-wait + 优雅停机超时 + preStop 时间 + 余量
      terminationGracePeriodSeconds: 70
      containers:
        - name: nacos-service
          ports:
            - containerPort: 8080

          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3

          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
            failureThreshold: 3

          # 可选：用于吸收 K8s Endpoints 到 kube-proxy 的传播延迟
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]
```

几个配置约束：

1. **`terminationGracePeriodSeconds` 必须大于整个停机预算**：`preStop + drain-wait + timeout-per-shutdown-phase + 余量`。上面的配置为 `5 + 40 + 15 = 60s`，留 10s 余量设为 70s。K8s 默认 30s 不够，超时后会直接 `SIGKILL`。
2. **`drain-wait` 必须覆盖调用方的实例缓存时间**：默认 40s 对应 LoadBalancer 默认约 35s 的缓存 TTL。如果消费端和网关统一把 `spring.cloud.loadbalancer.cache.ttl` 调小到 5s，`drain-wait` 也可以相应调到 8s 左右，整体停机时间会明显缩短。
3. **探针各司其职**：
   - liveness 只反映进程自身是否存活，不检查数据库等外部依赖，否则外部故障会导致 Pod 被反复重启。
   - readiness 在启动预热完成、注册成功后才变为 `UP`；停机开始后变为 `OUT_OF_SERVICE`，保护 K8s Service 直连流量，也是运维观察实例状态的手段。
   - 对走 Nacos 的流量，真正生效的是“Nacos 注销 + drain-wait”，K8s readiness 不影响 Nacos 路由。
4. **preStop 不是必需的**：如果流量都经过网关和 Nacos，应用内注销加等待就够了。只有存在 K8s Service 直连流量时，才需要用 preStop 吸收 Endpoints 和 kube-proxy 的传播延迟；并且 preStop 的耗时同样计入 `terminationGracePeriodSeconds`。

### 改造前后对比

| 阶段 | 改造前 | 改造后 |
| --- | --- | --- |
| 注册时机 | `WebServerInitializedEvent`，Web 容器刚启动 | `ApplicationReadyEvent`，所有 Runner 和预热完成 |
| 就绪与注册关系 | 先注册 Nacos，后变为 `ACCEPTING_TRAFFIC` | 先注册 Nacos，后变为 `ACCEPTING_TRAFFIC` |
| 注销时机 | `@PreDestroy`，Web 容器停止并排空之后 | `SmartLifecycle.stop()`，Web 容器停止之前 |
| 下线等待 | 无，注销后立即退出 | 可配置 `drain-wait`，期间正常服务 |
| K8s readiness | 只保护 K8s Service，管不到 Nacos 流量 | 与启动注册对齐；停机时提前变为 `OUT_OF_SERVICE` |
| K8s 终止预算 | 默认 30s 即可，但停机行为不可控 | 需覆盖 `drain-wait + 优雅停机超时 + preStop` |
| 注册失败 | 是否导致启动失败取决于 Nacos fail-fast 配置 | 注册异常直接终止启动，不会进入就绪状态 |

### 代码实现

[https://github.com/wangtaoj/spring-cloud-demo/tree/master/graceful-spring-boot-starter](https://github.com/wangtaoj/spring-cloud-demo/tree/master/graceful-spring-boot-starter)
