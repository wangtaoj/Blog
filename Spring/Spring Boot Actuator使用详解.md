### 前言

Spring Boot Actuator 是 Spring Boot 提供的“生产就绪”特性集合，它通过一组内置或自定义的**端点（Endpoint）**，把应用运行时的健康状态、指标、环境配置、日志级别、Bean 定义、线程栈等信息通过 HTTP 或 JMX 暴露出来。

本文基于 **Spring Boot 2.7.18**，内容涵盖：

* Actuator 的使用方式与核心模型
* 如何编写一个自定义端点
* `@Endpoint`、`@WebEndpoint`、`@EndpointWebExtension`、`@Selector` 等注解
* 参数映射规则，以及如何用 `@Selector` 匹配子路径
* 端点启用 & 暴露的相关配置
* 重要的内置端点（重点介绍 `health`，以及 `metrics`、`loggers`、`info` 等）
* 安全实践与常见问题

官方文档参考：https://docs.spring.io/spring-boot/docs/2.7.18/reference/html/actuator.html

### 一、快速开始

#### 1.1 引入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

引入后应用启动，默认只会通过 HTTP 暴露 `health` 端点，访问：

```text
GET http://localhost:8080/actuator/health
```

返回：

```json
{"status":"UP"}
```

`/actuator` 是 Web 端点的发现页（返回所有已暴露端点的链接，即 `_links`）。默认情况下只有 `health` 出现在这里。

#### 1.2 核心模型

理解 Actuator 只需要抓住三个概念：

| 概念 | 说明 |
| --- | --- |
| Endpoint（端点） | 一个具有唯一 `id` 的逻辑功能单元，例如 `health`、`metrics`。由 `@Endpoint`、`@WebEndpoint`、`@JmxEndpoint` 等注解标记的 Bean 描述 |
| Operation（操作） | 端点上的一个方法，由 `@ReadOperation`（读）、`@WriteOperation`（写）、`@DeleteOperation`（删）标记 |
| Exposure（暴露） | 端点通过哪种协议对外提供服务：Web（HTTP）、JMX 等。端点本身定义了操作，暴露层负责把操作适配成具体的协议语义 |

整体的工作流程大致如下：

1. `EndpointDiscoverer` 从 Spring 容器中找出所有带 `@Endpoint`（及其派生注解）的 Bean，以及带 `@EndpointWebExtension` / `@EndpointJmxExtension` 的扩展 Bean。
2. 扫描端点类中带 `@ReadOperation` / `@WriteOperation` / `@DeleteOperation` 的方法，为每个方法创建 `Operation` 及对应的 `OperationInvoker`（负责参数转换与反射调用）。
3. 不同暴露层各自发现端点：
   * `WebEndpointDiscoverer` 把操作转换为 `WebOperation`，计算出请求谓词（HTTP 方法、路径、consumes、produces），最终由 `WebMvcEndpointHandlerMapping`（Servlet 环境）或 `WebFluxEndpointHandlerMapping`（WebFlux 环境）注册成 MVC 路由。
   * `JmxEndpointDiscoverer` 把操作导出为 MBean。
4. 经过 include/exclude 过滤器决定最终暴露哪些端点。

Web 端点默认返回的 Content-Type 是 `application/vnd.spring-boot.actuator.v3+json`（也支持通过 `Accept: application/vnd.spring-boot.actuator.v2+json` 获取 v2 格式，v2 与 v3 的数据结构略有差异，例如健康详情的字段位置不同）。

### 二、端点相关注解

#### 2.1 端点定义注解

| 注解 | 作用 | 说明 |
| --- | --- | --- |
| `@Endpoint(id = "...")` | 定义一个通用端点 | 不绑定具体协议，可以被 Web 和 JMX 两种暴露层发现（前提是对应暴露方式开启且包含该端点）。推荐优先使用 |
| `@WebEndpoint(id = "...")` | 只通过 Web 暴露的端点 | 本质上是 `@Endpoint` + `@FilteredEndpoint(WebEndpointFilter.class)`，JMX 发现器会忽略它。例如内置的 `heapdump`、`logfile`、`prometheus` |
| `@JmxEndpoint(id = "...")` | 只通过 JMX 暴露的端点 | 仅 JMX 发现器能发现 |
| `@EndpointWebExtension(endpoint = XxxEndpoint.class)` | 某个端点的 Web 扩展 | 用于给已有端点增加 Web 专属操作，或覆盖其 Web 端行为（例如精确控制 HTTP 状态码） |
| `@EndpointJmxExtension(endpoint = XxxEndpoint.class)` | 某个端点的 JMX 扩展 | 与 Web 扩展对称，只影响 JMX |

另外还有两个早期用于完全自定义 MVC 语义的注解 `@ControllerEndpoint`、`@RestControllerEndpoint`（方法上直接使用 `@GetMapping`、`@PostMapping` 等）。它们只能在 Web 层使用，丧失了跨协议能力，Spring Boot 官方也建议优先使用 `@Endpoint` 或 `@WebEndpoint`，本文不展开。

端点 Bean 必须注册到 Spring 容器中（`@Component` 或通过 `@Bean` 方法注册），否则不会被发现。

`@Endpoint` 的 `id` 有格式要求（见 `EndpointId` 校验逻辑）：

* 只能包含字母、数字以及 `.`、`-`（其中 `.` 和 `-` 属于遗留写法，使用时会打印迁移警告，建议只用字母和数字）
* 不能以数字开头，也不能以大写字母开头
* 比较时忽略大小写和标点符号

例如 `@Endpoint(id = "customcache")` 是合法的，`@Endpoint(id = "Custom-Cache")` 则不推荐。

#### 2.2 操作注解

| 注解 | 语义 | Web 映射的 HTTP 方法 |
| --- | --- | --- |
| `@ReadOperation` | 读取数据，无副作用 | `GET` |
| `@WriteOperation` | 修改状态 | `POST` |
| `@DeleteOperation` | 删除资源 | `DELETE` |

这三个注解都有 `produces` 和 `producesFrom` 属性，用于声明响应媒体类型。例如内置的 `LogFileWebEndpoint`：

```java
@WebEndpoint(id = "logfile")
public class LogFileWebEndpoint {

    @ReadOperation(produces = "text/plain; charset=UTF-8")
    public Resource logFile() {
        // ...
        return logFileResource;
    }
}
```

#### 2.3 参数与扩展注解

| 注解 | 作用 |
| --- | --- |
| `@Selector` | 标记方法参数来自 URL 路径（路径选择器），决定端点的子路径 |
| `@Nullable`（`org.springframework.lang.Nullable`） | 标记参数可选；未标注的参数默认必填 |
| `@EndpointConverter` | 作为 `@Qualifier` 使用，标记用于端点参数转换的自定义 `Converter` Bean |

### 三、编写自定义端点

#### 3.1 完整示例

下面实现一个内存缓存管理端点 `customcache`，演示读、写、删除、普通参数、`@Selector` 路径参数以及 `@Selector(match = Match.ALL_REMAINING)` 捕获剩余路径。

```java
package com.example.actuatordemo;

import java.util.LinkedHashMap;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

import org.springframework.boot.actuate.endpoint.annotation.DeleteOperation;
import org.springframework.boot.actuate.endpoint.annotation.Endpoint;
import org.springframework.boot.actuate.endpoint.annotation.ReadOperation;
import org.springframework.boot.actuate.endpoint.annotation.Selector;
import org.springframework.boot.actuate.endpoint.annotation.Selector.Match;
import org.springframework.boot.actuate.endpoint.annotation.WriteOperation;
import org.springframework.lang.Nullable;
import org.springframework.stereotype.Component;

@Component
@Endpoint(id = "customcache")
public class CustomCacheEndpoint {

    private final Map<String, String> store = new ConcurrentHashMap<>();

    /**
     * GET /actuator/customcache?prefix=xxx
     * prefix 为普通参数，可为空
     */
    @ReadOperation
    public Map<String, Object> cache(@Nullable String prefix) {
        Map<String, String> result = new LinkedHashMap<>();
        this.store.forEach((k, v) -> {
            if (prefix == null || k.startsWith(prefix)) {
                result.put(k, v);
            }
        });
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("size", this.store.size());
        response.put("entries", result);
        return response;
    }

    /**
     * GET /actuator/customcache/{name}
     * 返回 null 时，Web 层对 GET 请求响应 404
     */
    @ReadOperation
    public Map<String, Object> cacheEntry(@Selector String name) {
        String value = this.store.get(name);
        if (value == null) {
            return null;
        }
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("name", name);
        response.put("value", value);
        return response;
    }

    /**
     * GET /actuator/customcache/{group}/{name}
     * 多个 @Selector 按声明顺序组成多级路径
     */
    @ReadOperation
    public Map<String, Object> cacheNested(@Selector String group, @Selector String name) {
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("group", group);
        response.put("name", name);
        response.put("value", this.store.get(group + ":" + name));
        return response;
    }

    /**
     * GET /actuator/customcache/{*path}
     * Match.ALL_REMAINING 捕获剩余全部路径段
     */
    @ReadOperation
    public Map<String, Object> pathInfo(@Selector(match = Match.ALL_REMAINING) String... path) {
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("path", path);
        response.put("length", path.length);
        return response;
    }

    /**
     * POST /actuator/customcache/{name}
     * 参数通过 JSON 请求体或 query 参数传递
     */
    @WriteOperation
    public Map<String, Object> put(@Selector String name, String value, @Nullable String group) {
        String key = (group != null ? group + ":" : "") + name;
        this.store.put(key, value);
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("key", key);
        response.put("value", value);
        return response;
    }

    /**
     * DELETE /actuator/customcache/{name}
     * 返回 null 时，Web 层对非 GET 请求响应 204 No Content
     */
    @DeleteOperation
    public Map<String, Object> remove(@Selector String name) {
        String removed = this.store.remove(name);
        if (removed == null) {
            return null;
        }
        Map<String, Object> response = new LinkedHashMap<>();
        response.put("name", name);
        response.put("removed", removed);
        return response;
    }
}
```

启用并暴露该端点（默认只暴露 `health`，不显式包含的话访问会 404）：

```properties
management.endpoints.web.exposure.include=health,customcache
```

#### 3.2 访问效果

```bash
# 查询列表（普通 query 参数可选）
curl http://localhost:8080/actuator/customcache
# {"size":0,"entries":{}}

# 写入：JSON 请求体
curl -X POST -H 'Content-Type: application/json' \
     -d '{"value":"hello"}' \
     http://localhost:8080/actuator/customcache/foo
# {"key":"foo","value":"hello"}

# 写入：参数也可以放在 query string 中
# 注意：方法上有非 @Selector 参数时，POST 请求需要带 Content-Type: application/json，否则会返回 415
curl -X POST -H 'Content-Type: application/json' \
     'http://localhost:8080/actuator/customcache/bar?value=world&group=g1'
# {"key":"g1:bar","value":"world"}

# 查询单个
curl http://localhost:8080/actuator/customcache/foo
# {"name":"foo","value":"hello"}

# 查询不存在的条目，返回 404
curl -i http://localhost:8080/actuator/customcache/missing
# HTTP/1.1 404

# 两级路径选择器
curl http://localhost:8080/actuator/customcache/g1/bar
# {"group":"g1","name":"bar","value":"world"}

# ALL_REMAINING 捕获三段路径
curl http://localhost:8080/actuator/customcache/a/b/c
# {"path":["a","b","c"],"length":3}

# 删除
curl -X DELETE http://localhost:8080/actuator/customcache/foo
# {"name":"foo","removed":"hello"}

# 再次删除返回 204
curl -i -X DELETE http://localhost:8080/actuator/customcache/foo
# HTTP/1.1 204
```

同时发现页 `/actuator` 中会多出类似下面的链接：

```json
{
  "customcache": {"href": "http://localhost:8080/actuator/customcache", "templated": false},
  "customcache-name": {"href": "http://localhost:8080/actuator/customcache/{name}", "templated": true},
  "customcache-group-name": {"href": "http://localhost:8080/actuator/customcache/{group}/{name}", "templated": true},
  "customcache-path": {"href": "http://localhost:8080/actuator/customcache/{*path}", "templated": true}
}
```

### 四、参数映射详解

Actuator 不依赖 Spring MVC 的 `@RequestParam` / `@PathVariable` 来绑定参数，而是有一套自己的参数解析机制，核心是 `OperationInvoker` + `ParameterValueMapper`（默认基于 `ApplicationConversionService`）。

#### 4.1 普通参数（非 `@Selector`）

普通参数按**参数名**匹配来源，Web 层的取值优先级如下（来自 `AbstractWebMvcEndpointHandlerMapping`）：

1. 路径模板变量（`@Selector` 参数）
2. `ALL_REMAINING` 捕获的剩余路径段
3. 请求体（仅 `POST` 请求且 Content-Type 为 JSON 时解析，本质是 `Map<String, String>`）
4. Query 参数（同名时优先级最高，会覆盖请求体中的值）

几个关键点：

* `GET` / `DELETE` 只从路径和 query 参数取值；只有 `POST` 会解析请求体。
* `@WriteOperation` 方法如果存在非 `@Selector` 参数，Spring MVC 会要求请求的 Content-Type 匹配端点支持的媒体类型（`application/vnd.spring-boot.actuator.v3+json`、`application/vnd.spring-boot.actuator.v2+json`、`application/json`），否则返回 `415 Unsupported Media Type`。即使参数全放在 query string 中，也建议带上 `Content-Type: application/json`。
* 对于 `POST` 请求，请求体中的参数与 query 参数同名时，query 参数会覆盖请求体中的值。

访问方式对应关系：

```text
GET  /actuator/customcache?prefix=user     -> cache(String prefix = "user")
GET  /actuator/customcache/foo             -> cacheEntry(String name = "foo")
GET  /actuator/customcache/g1/foo          -> cacheNested(String group = "g1", String name = "foo")
POST /actuator/customcache/foo  body:{"value":"v"}  -> put(String name = "foo", String value = "v")
```

必填与可选：

* 默认所有非 `@Selector` 参数都是**必填**的，缺失时会抛出 `MissingParametersException`，Web 层返回 `400 Bad Request`。
* 加上 `@Nullable`（`org.springframework.lang.Nullable`）或者 JSR-305 的 `@Nonnull` 语义（`when = When.MAYBE`）后变为可选。

```bash
# 缺少必填参数 value，返回 400
curl -i -X POST -H 'Content-Type: application/json' -d '{}' \
     http://localhost:8080/actuator/customcache/foo
# HTTP/1.1 400
```

> 注意：Spring Boot 默认 `server.error.include-message=never`，所以这个 400 响应体里默认看不到具体缺失了哪个参数。

参数类型转换：

参数值本质上来自路径/query 的字符串或 JSON 中的字符串，Actuator 使用 `ApplicationConversionService` 转换成方法参数类型，常见类型开箱即用：

* 基本类型及包装类型、`BigDecimal`、`String`
* 枚举（如日志级别 `LogLevel`）
* `Duration`、`DataSize`
* 日期时间类型
* 集合类型（如 `List<String>`，可使用逗号分隔或同名多值 query 参数，例如内置 `metrics` 端点接收 `List<String> tag`）

如果需要对自定义类型做转换，可以注册一个 `Converter` 并加上 `@EndpointConverter` 限定符：

```java
@Bean
@EndpointConverter
public Converter<String, Version> versionConverter() {
    return Version::parse;
}
```

> 参数名是通过编译时的 `-parameters` 参数（或调试信息）获取的。`spring-boot-starter-parent` 默认已为 `maven-compiler-plugin` 开启 `-parameters`，如果工程自定义了编译配置，注意保留该选项，否则可能出现参数名丢失导致参数无法绑定。

#### 4.2 特殊参数（按类型注入）

除普通参数和 `@Selector` 外，操作方法的某些参数可以按**类型**直接注入，不需要从请求中传值：

| 类型 | 说明 |
| --- | --- |
| `SecurityContext` | `org.springframework.boot.actuate.endpoint.SecurityContext`，可获取当前 `Principal` 及角色判断 |
| `java.security.Principal` | 当前认证用户，未认证时为 `null` |
| `ApiVersion` | Web 扩展中可用于区分 v2 / v3 响应格式 |
| `WebServerNamespace` | Web 请求所在的服务命名空间（`server` 或 `management`），主要在主端口与管理端口分离时有意义 |
| `Producible` 枚举类型 | 根据请求的 `Accept` 头解析出对应的媒体类型枚举（如 `ApiVersion`） |

内置的 `HealthEndpointWebExtension` 就使用了这些特殊参数：

```java
@ReadOperation
public WebEndpointResponse<HealthComponent> health(ApiVersion apiVersion, WebServerNamespace serverNamespace,
        SecurityContext securityContext, @Selector(match = Match.ALL_REMAINING) String... path) {
    // ...
}
```

#### 4.3 `@Selector` 与子路径匹配

`@Selector` 用在方法参数上，表示该参数绑定到 URL 路径段。它是 Actuator 端点的“路径变量”。

**基本规则：**

1. 默认 `match = Selector.Match.SINGLE`，匹配**单个**路径段。
2. 标注了 `@Selector` 的参数会按声明顺序追加到端点根路径之后，组成路由路径。例如方法 `foo(@Selector String a, String b, @Selector String c)` 中 `a`、`c` 是路径参数、`b` 是 query/body 参数，生成的路径是 `/端点id/{a}/{c}`。
3. 参数类型通常为 `String`，也可以由 ConversionService 转换（`Selector.Match.SINGLE` 从单个字符串转换）。
4. `@Selector(match = Selector.Match.ALL_REMAINING)` 用于捕获**剩余的全部路径段**，常用于实现“任意子路径”的端点，例如 `/actuator/health/db`、`/actuator/health/redis` 以及嵌套组件路径。约束如下：
   * 一个端点方法中最多只能有一个 `ALL_REMAINING` 选择器；
   * 它必须是所有 `@Selector` 参数中的最后一个；
   * 对应的参数类型应为 `String...`（`String[]`），因为捕获结果会以路径段数组传入，例如 `["a", "b", "c"]`。
5. `@Selector` 参数是路径的一部分，路径不匹配时请求根本不会路由到该方法（返回 404）；它无法像普通参数那样通过 `@Nullable` 变成“可选”。

**匹配示例（对应前面 `CustomCacheEndpoint`）：**

| 方法签名 | 生成的路径模板 | 请求 | 结果 |
| --- | --- | --- | --- |
| `cache(@Nullable String prefix)` | `/customcache` | `GET /actuator/customcache?prefix=abc` | `prefix = "abc"` |
| `cacheEntry(@Selector String name)` | `/customcache/{name}` | `GET /actuator/customcache/foo` | `name = "foo"` |
| `cacheNested(@Selector String group, @Selector String name)` | `/customcache/{group}/{name}` | `GET /actuator/customcache/g1/bar` | `group = "g1"`, `name = "bar"` |
| `pathInfo(@Selector(match = Match.ALL_REMAINING) String... path)` | `/customcache/{*path}`（MVC 中注册为 `/**`） | `GET /actuator/customcache/a/b/c` | `path = ["a", "b", "c"]` |

**路径优先级：**

同一个端点下可以定义多个读操作，它们的路径不同。当精确路径与通配路径都能匹配时，更具体的模式优先。例如：

* `GET /actuator/customcache/g1/bar` 有两段路径，匹配的是 `{group}/{name}`，而不是 `{*path}`；
* `GET /actuator/customcache/a/b/c` 有三段路径，`{group}/{name}` 不匹配，于是落到 `{*path}`，结果为 `["a","b","c"]`；
* 内置的 `health` 端点也采用同样的组合：无参的 `@ReadOperation` 对应 `/actuator/health`，带 `ALL_REMAINING` 的操作对应 `/actuator/health/{*path}`，从而实现根健康检查和任意组件路径的访问。

#### 4.4 返回值处理

| 返回值 | Web 行为 |
| --- | --- |
| 普通对象（POJO、`Map`、集合等） | 序列化为 JSON，状态码 200 |
| `null` | `GET`（读操作）返回 `404 Not Found`；非 `GET`（写/删除操作）返回 `204 No Content` |
| `void` | 等价于返回 `null`，读操作为 404，写/删除操作为 204 |
| `WebEndpointResponse<T>` | 可自定义 HTTP 状态码、响应体和 Content-Type（仅 Web 暴露层识别） |
| `Resource`（如文件） | 以二进制流返回，默认 `application/octet-stream`，可通过 `@ReadOperation(produces = ...)` 指定类型 |
| `Flux<T>`（Web 环境） | 收集为 List 后按 JSON 返回 |

`WebEndpointResponse` 在使用 `@EndpointWebExtension` 时非常有用，内置的很多 Web 扩展都用它返回精确的状态码，例如缓存不存在返回 404、参数错误返回 400。

### 五、`@EndpointWebExtension` 详解

`@EndpointWebExtension` 本身不是一个新的端点，而是给**已有端点**提供的 Web 专属扩展。它解决两类问题：

1. **覆盖已有操作的 Web 行为**：同一个端点在不同协议下需要不同的响应形态（例如健康端点在 JMX 下直接返回对象，在 Web 下需要根据状态映射 HTTP 状态码），此时用 Web 扩展提供与端点操作“请求谓词相同”的操作即可覆盖它。
2. **增加仅 Web 可表达的操作**：例如需要返回 `WebEndpointResponse` 控制状态码、返回 `Resource`、访问 `SecurityContext` 或 `ApiVersion` 等。

关键原理（来自 `EndpointDiscoverer` / `WebEndpointDiscoverer`）：

* 扩展 Bean 用 `@EndpointWebExtension(endpoint = XxxEndpoint.class)` 标记，`endpoint` 必须是已存在的端点类，否则启动时会报错：`Invalid extension ...: no endpoint found with id ...`。
* 发现器会把扩展类中的操作与端点本身的操作用 `OperationKey`（Web 端的 key 是请求谓词：规范化路径 + HTTP 方法 + consumes + produces）归并；**同 key 的扩展操作会替换端点的原操作**，不同 key 的则是新增操作。
* 同一个端点在同一个发现器中只允许一个扩展 Bean，否则报 `Found multiple extensions for the endpoint bean ...`；最终如果仍存在重复操作会报 `Unable to map duplicate endpoint operations`。
* Web 扩展只影响 Web 暴露层，不影响 JMX（JMX 扩展对应 `@EndpointJmxExtension`）。

#### 5.1 扩展示例

给上面的 `CustomCacheEndpoint` 添加 Web 扩展，覆盖 `GET /actuator/customcache/{name}`：当条目不存在时返回 404（虽然端点返回 `null` 时也会得到 404，但扩展还能在需要时返回其他状态码或自定义响应结构）。

```java
package com.example.actuatordemo;

import java.util.Map;

import org.springframework.boot.actuate.endpoint.annotation.ReadOperation;
import org.springframework.boot.actuate.endpoint.annotation.Selector;
import org.springframework.boot.actuate.endpoint.web.WebEndpointResponse;
import org.springframework.boot.actuate.endpoint.web.annotation.EndpointWebExtension;
import org.springframework.stereotype.Component;

@Component
@EndpointWebExtension(endpoint = CustomCacheEndpoint.class)
public class CustomCacheWebExtension {

    private final CustomCacheEndpoint delegate;

    public CustomCacheWebExtension(CustomCacheEndpoint delegate) {
        this.delegate = delegate;
    }

    /**
     * 与 CustomCacheEndpoint#cacheEntry 的请求谓词相同：
     * GET /actuator/customcache/{name}
     * 因此会替换端点的原读操作
     */
    @ReadOperation
    public WebEndpointResponse<Map<String, Object>> cacheEntry(@Selector String name) {
        Map<String, Object> result = this.delegate.cacheEntry(name);
        if (result == null) {
            return new WebEndpointResponse<>(WebEndpointResponse.STATUS_NOT_FOUND);
        }
        return new WebEndpointResponse<>(result, WebEndpointResponse.STATUS_OK);
    }
}
```

说明：示例中直接注入 delegate 并委托给它，这是内置扩展（如 `CachesEndpointWebExtension`、`EnvironmentEndpointWebExtension`）的通用写法。

内置的 `HealthEndpointWebExtension` 是覆盖最典型的例子：`HealthEndpoint` 是通用端点（Web/JMX 共用），Web 扩展重写了健康检查操作，使其返回 `WebEndpointResponse<HealthComponent>` 并根据健康状态取 HTTP 状态码（`DOWN` → 503 等）。

#### 5.2 `@WebEndpoint` 示例

如果某个端点只打算通过 HTTP 提供，并且不需要跨协议复用，可以直接用 `@WebEndpoint`。例如内置的 `heapdump`、`logfile` 都是 `@WebEndpoint`：

```java
@Component
@WebEndpoint(id = "featureflags")
public class FeatureFlagsEndpoint {

    @ReadOperation
    public Map<String, Boolean> flags() {
        return Map.of("newCheckout", true);
    }
}
```

它和 `@Endpoint` 的写法完全一样，区别只是 `WebEndpointFilter` 会让 JMX 发现器跳过它。

#### 5.3 让自定义端点遵循 enabled 配置

使用 `@Component` 直接注册的自定义端点有几个容易忽略的行为（Spring Boot 2.7.18 实测）：

* `management.endpoints.web.exposure.include/exclude` 对它是生效的；
* `management.endpoint.<id>.enabled=false` **不生效**，端点 Bean 依然会被创建和暴露（如果是 Web 包含的话）；
* `@Endpoint(enableByDefault = false)` 对它也不生效。

原因是 `management.endpoint.<id>.enabled`、`enableByDefault` 这些逻辑集中在 `@ConditionalOnAvailableEndpoint` 条件里，内置端点的自动配置类都标注了这个注解，而普通 `@Component` 端点不会经过它。

如果你希望自定义端点像内置端点一样受“启用 + 暴露”配置控制，可以改用 `@Bean` + `@ConditionalOnAvailableEndpoint`（注意需要去掉端点类上的 `@Component`，否则组件扫描仍会绕过条件把它注册进容器）：

```java
import org.springframework.boot.actuate.autoconfigure.endpoint.condition.ConditionalOnAvailableEndpoint;

@Configuration
public class EndpointConfiguration {

    @Bean
    @ConditionalOnAvailableEndpoint
    public CustomCacheEndpoint customCacheEndpoint() {
        return new CustomCacheEndpoint();
    }
}
```

`@ConditionalOnAvailableEndpoint` 会检查：

1. `management.endpoint.<id>.enabled`，未配置时回退到 `management.endpoints.enabled-by-default`，再回退到 `@Endpoint` 的 `enableByDefault`；
2. 该端点是否被 Web、JMX 或 Cloud Foundry 任意一种方式暴露。

只有两者都满足时端点 Bean 才会被注册。（`@ConditionalOnAvailableEndpoint` 也可以放在扩展 Bean 的 `@Bean` 方法上。）

### 六、配置详解

Actuator 的配置围绕“**启用（enabled）**”和“**暴露（exposure）**”两个维度展开：

* **启用**：端点 Bean 是否被创建（只对自动配置的内置端点，以及使用了 `@ConditionalOnAvailableEndpoint` 的自定义端点有意义）。
* **暴露**：端点是否通过 Web / JMX 对外可用，对**所有**端点生效（由发现器的 include/exclude 过滤器处理）。

一个端点要能通过 HTTP 访问，需要：已启用 + 已在 `management.endpoints.web.exposure` 中包含；JMX 同理。

#### 6.1 启用与暴露配置项

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `management.endpoints.enabled-by-default` | 未设置 | 全局默认启用开关；未设置时回退到端点自身的 `enableByDefault`（除 `shutdown` 为 `false` 外，内置端点均为 `true`） |
| `management.endpoint.<id>.enabled` | 回退到上一项 | 单个端点的启用开关，优先级最高。例如 `management.endpoint.shutdown.enabled=true` |
| `management.endpoints.web.exposure.include` | `health` | Web 暴露的端点列表，支持 `*` 表示全部 |
| `management.endpoints.web.exposure.exclude` | 空 | Web 排除的端点列表；排除优先于包含 |
| `management.endpoints.jmx.exposure.include` | `*` | JMX 暴露的端点列表，默认全部 |
| `management.endpoints.jmx.exposure.exclude` | 空 | JMX 排除的端点列表 |
| `spring.jmx.enabled` | `false` | Spring Boot 2.7 默认关闭 JMX；需要配置为 `true` 才会导出 JMX 端点 |

几个示例：

```properties
# 关闭所有端点的默认启用，只开启 health 和 info
management.endpoints.enabled-by-default=false
management.endpoint.health.enabled=true
management.endpoint.info.enabled=true

# Web 暴露全部，但排除敏感端点（排除优先）
management.endpoints.web.exposure.include=*
management.endpoints.web.exposure.exclude=env,beans,heapdump,threaddump,shutdown

# 开启 JMX 并只暴露 health
spring.jmx.enabled=true
management.endpoints.jmx.exposure.include=health
```

> 内置端点的 `enabled` 与 `exposure` 都是通过自动配置类上的 `@ConditionalOnAvailableEndpoint` 同时判定的：如果某端点既没有在 Web 暴露，也没有在 JMX 暴露（且未在 Cloud Foundry 环境），那么它对应的 Bean 根本不会被创建，自然也注册不到容器中。

#### 6.2 Web 路径与端口配置

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `management.endpoints.web.base-path` | `/actuator` | Web 端点的公共基础路径 |
| `management.endpoints.web.path-mapping.<id>` | 无 | 自定义某个端点的路径段，例如 `management.endpoints.web.path-mapping.health=healthcheck` 后访问 `/actuator/healthcheck` |
| `management.endpoints.web.discovery.enabled` | `true` | 是否在基础路径上提供 `_links` 发现页 |
| `management.server.port` | 与 `server.port` 相同 | 管理端点的独立 HTTP 端口；`-1` 表示禁用 HTTP 端点；`0` 表示随机端口 |
| `management.server.address` | 无 | 管理端口绑定的地址（需要配置独立的 `management.server.port`） |
| `management.server.base-path` | 空 | 管理服务器的基础路径（需要独立管理端口），例如 `/manage` |
| `management.server.ssl.*` | 无 | 管理服务器的独立 SSL 配置（需要独立管理端口） |

路径规则：

* 同端口时，Web 端点路径 = `server.servlet.context-path` + `management.endpoints.web.base-path` + 端点路径（端点路径默认为端点 id，可被 `path-mapping` 覆盖，再拼接 `@Selector` 部分）。
* 独立管理端口时，Spring Boot 会创建一个子 `ApplicationContext` 和独立的 Web 服务器，管理端点路径 = `management.server.base-path` + `management.endpoints.web.base-path` + 端点路径。主端口不再提供 Actuator 端点。

例如：

```properties
server.port=8080
management.server.port=8081
management.server.base-path=/manage
management.endpoints.web.base-path=/actuator
```

实际访问地址为 `http://localhost:8081/manage/actuator/health`（`/manage` 与 `/actuator` 会叠加）。如果只需要独立端口而不想加前缀，保持 `management.server.base-path` 为空即可。

独立管理端口的典型用途：

* 只在内网/本机暴露管理端点：`management.server.address=127.0.0.1` + 防火墙或网关限制；
* 管理端口单独配置 SSL；
* 主业务端口与管理端口拥有不同的安全策略。

#### 6.3 CORS 配置

当管理端点需要被浏览器跨域访问时可以配置：

```properties
management.endpoints.web.cors.allowed-origins=https://admin.example.com
management.endpoints.web.cors.allowed-methods=GET,POST,DELETE
management.endpoints.web.cors.allowed-headers=*
management.endpoints.web.cors.max-age=1800
```

* 只有在配置了 `allowed-origins` 或 `allowed-origin-patterns` 后 CORS 才会启用。
* 开启 `allow-credentials=true` 时，`allowed-origins` 不能使用 `*`，需要用 `allowed-origin-patterns`。

#### 6.4 读操作结果缓存

对于没有入参的读操作（`@ReadOperation`），可以按端点配置结果缓存时间：

```properties
management.endpoint.metrics.cache.time-to-live=10s
```

原理是 `EndpointAutoConfiguration` 注册的 `CachingOperationInvokerAdvisor`，它只对 `READ` 操作生效，且要求所有必填参数都是可缓存键类型（如 `Principal`、`ApiVersion`、`WebServerNamespace` 等）。缓存 key 包含 `ApiVersion`、`Principal`、`WebServerNamespace`，带有普通入参的读操作不会被缓存（每次直接调用）。该配置对自定义端点同样生效。

#### 6.5 安全配置

如果 classpath 中存在 Spring Security，且应用没有自定义 `SecurityFilterChain`，Spring Boot 会通过 `ManagementWebSecurityAutoConfiguration` 自动配置一套默认规则：

* `EndpointRequest.to(HealthEndpoint.class)` 允许所有请求访问（即健康端点默认放行）；
* 其他所有请求都需要认证（表单登录 + HTTP Basic）。

一旦用户自定义了 `SecurityFilterChain`，该自动配置会完全退让，需要自行保护管理端点。常用写法：

```java
import org.springframework.boot.actuate.autoconfigure.security.servlet.EndpointRequest;
import org.springframework.boot.actuate.health.HealthEndpoint;
import org.springframework.boot.actuate.info.InfoEndpoint;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeRequests(requests -> requests
            // 健康检查和 info 允许匿名访问
            .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
            // 其他所有 Actuator 端点需要 ACTUATOR 角色（包含发现页 /actuator）
            .requestMatchers(EndpointRequest.toAnyEndpoint()).hasRole("ACTUATOR")
            // 其余业务接口按需配置
            .anyRequest().authenticated())
        .httpBasic();
    return http.build();
}
```

`EndpointRequest` 还提供 `.excluding(...)`、`.excludingLinks()`、`EndpointRequest.toLinks()` 等方法按需组合。若管理端点配置在独立端口，`EndpointRequest` 会自动识别管理上下文中的端点路径。

### 七、内置端点

#### 7.1 内置端点一览

Spring Boot 2.7.18 自带的主要端点如下（大多数是 `@Endpoint`，可同时通过 Web/JMX 暴露；标注“仅 Web”的是 `@WebEndpoint`）：

| ID | 说明 | 备注 |
| --- | --- | --- |
| `auditevents` | 审计事件 | 需要有 `AuditEventRepository` Bean |
| `beans` | 应用中的 Bean 定义及依赖关系 | |
| `caches` | 缓存信息，支持删除/清空缓存 | 需要 `CacheManager` |
| `conditions` | 自动配置的条件评估报告 | |
| `configprops` | `@ConfigurationProperties` Bean 的配置报告 | 敏感值默认脱敏 |
| `env` | Spring `Environment` 属性 | 敏感值默认脱敏 |
| `flyway` | Flyway 数据库迁移记录 | 使用了 Flyway 时生效 |
| `health` | 健康检查 | **Web 默认唯一暴露的端点** |
| `heapdump` | 下载 JVM 堆转储文件（hprof） | 仅 Web；GET `/actuator/heapdump` |
| `httptrace` | 最近的 HTTP 请求-响应跟踪信息 | 需要提供 `HttpTraceRepository` Bean（如 `InMemoryHttpTraceRepository`）；3.x 中改名为 `httpexchanges` |
| `info` | 应用信息 | 结合 `info.*` 属性和 `InfoContributor` |
| `integrationgraph` | Spring Integration 图 | 使用了 Spring Integration 时生效 |
| `loggers` | 查看及动态调整日志级别 | 支持 GET / POST |
| `liquibase` | Liquibase 数据库迁移记录 | 使用了 Liquibase 时生效 |
| `mappings` | Spring MVC / WebFlux 的请求映射信息 | |
| `metrics` | Micrometer 指标列表及单个指标详情 | |
| `prometheus` | Prometheus 格式的指标抓取端点 | 仅 Web；需要 `micrometer-registry-prometheus` 依赖 |
| `quartz` | Quartz 任务信息 | 使用了 Quartz 时生效 |
| `scheduledtasks` | `@Scheduled` 定时任务信息 | |
| `sessions` | Spring Session 会话信息，支持按会话 ID 删除 | 需要 Spring Session 的 `FindByIndexNameSessionRepository` |
| `shutdown` | 优雅关闭应用 | `enableByDefault = false`，默认禁用；仅 `POST`，需先开启 |
| `startup` | 应用启动各阶段耗时（`ApplicationStartup`） | 需要配置 `BufferingApplicationStartup` |
| `threaddump` | 线程栈信息 | |
| `logfile` | 获取日志文件内容 | 仅 Web；需要配置 `logging.file.name` / `logging.file.path` 或 `management.endpoint.logfile.external-file` |

常见的开启方式：

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus,loggers
```

#### 7.2 `health` 健康检查端点

`health` 是最常用的端点，支持查看整体健康状况以及各个组件（如数据库、磁盘、Redis）的健康详情。

##### 7.2.1 响应结构与详情展示级别

默认情况下（`show-details=never`），`/actuator/health` 只返回汇总状态：

```json
{"status":"UP"}
```

配置 `management.endpoint.health.show-details=always` 后，Web 端返回：

```json
{
  "status": "UP",
  "components": {
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 994662584320,
        "free": 619840897024,
        "threshold": 10485760,
        "exists": true
      }
    },
    "livenessState": {"status": "UP"},
    "ping": {"status": "UP"},
    "readinessState": {"status": "UP"}
  },
  "groups": ["liveness", "readiness"]
}
```

> 如果请求 `Accept: application/vnd.spring-boot.actuator.v2+json`，v2 结构下 `details` 位于第一层，而 `components` 是 v3 的字段。

展示级别配置：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `management.endpoint.health.show-details` | `never` | `never`：不展示详情；`always`：总是展示；`when-authorized`：仅已认证（且有权限）的用户展示 |
| `management.endpoint.health.show-components` | 未设置 | 是否展示组件列表，未设置时沿用 `show-details` 的设置 |
| `management.endpoint.health.roles` | 空 | 配合 `when-authorized` 使用，只有具备这些角色之一才展示详情；为空时任意已认证用户均可查看 |

补充行为（实测）：

* 当详情/组件不可见时，访问组件子路径（如 `/actuator/health/diskSpace`）会返回 404；只有根路径可用。
* `when-authorized` 判断用户是否有权限时同时支持 Servlet 角色和 Spring Security 的 `GrantedAuthority`（可匹配 `ROLE_XXX` 形式）。
* `/actuator/health/{组件名}` 可以单独查询某个组件；`/actuator/health/{组件/子组件}` 支持层级组件，例如 `CompositeHealthContributor` 形成的嵌套结构。不存在的组件返回 404。

##### 7.2.2 健康状态与 HTTP 状态码

内置状态常量在 `Status` 中定义：`UP`、`DOWN`、`OUT_OF_SERVICE`、`UNKNOWN`，也可以通过 `Health.status("XXX")` 自定义状态码。

聚合规则由 `StatusAggregator` 决定，默认优先级顺序：

```properties
# 默认值即为该顺序，越靠前越严重
management.endpoint.health.status.order=DOWN,OUT_OF_SERVICE,UP,UNKNOWN
```

HTTP 状态码映射由 `HttpCodeStatusMapper` 决定，默认：

| 健康状态 | HTTP 状态码 |
| --- | --- |
| `UP` / `UNKNOWN` 及其他状态 | 200 |
| `DOWN` | 503 |
| `OUT_OF_SERVICE` | 503 |

可以自定义映射：

```properties
management.endpoint.health.status.http-mapping.MY_STATUS=500
```

也可以自定义 `StatusAggregator` 或 `HttpCodeStatusMapper` Bean 覆盖默认行为。

##### 7.2.3 健康分组（Health Groups）

可以把健康指标按需分组，独立控制成员、详情展示和 HTTP 状态映射：

```properties
# 自定义一个只包含磁盘和数据库的健康分组
management.endpoint.health.group.custom.include=diskSpace,db
management.endpoint.health.group.custom.show-details=always

# 也可以使用 exclude 排除某些指标（exclude 优先于 include）
# management.endpoint.health.group.custom.exclude=diskSpace
```

访问方式：

```bash
curl http://localhost:8080/actuator/health/custom
curl http://localhost:8080/actuator/health/custom/diskSpace
```

分组配置项（前缀 `management.endpoint.health.group.<名称>`）：

| 配置项 | 说明 |
| --- | --- |
| `include` | 包含的健康指标 ID 列表，`*` 表示全部 |
| `exclude` | 排除的健康指标 ID 列表 |
| `show-details` / `show-components` | 分组自己的展示级别，未配置时继承主配置 |
| `roles` | 分组自己的授权角色 |
| `status.order` / `status.http-mapping` | 分组自己的状态聚合顺序与 HTTP 状态码映射 |
| `additional-path` | 把分组额外映射到主端口或管理端口的指定路径，格式为 `server:/livez` 或 `management:/xxx` |

访问不存在的分组名会被当成普通组件名处理；访问不属于该分组的组件返回 404。

##### 7.2.4 Liveness / Readiness 探针

在 Kubernetes 等容器环境下，通常需要区分存活探针（liveness）与就绪探针（readiness）：

```properties
management.endpoint.health.probes.enabled=true
```

启用后会自动注册两个健康指标和对应分组：

```json
GET /actuator/health/liveness
{"status":"UP"}

GET /actuator/health/readiness
{"status":"UP"}
```

* `liveness` 分组包含 `livenessState`：`LivenessState.CORRECT` → `UP`，`LivenessState.BROKEN` → `DOWN`
* `readiness` 分组包含 `readinessState`：`ReadinessState.ACCEPTING_TRAFFIC` → `UP`，`ReadinessState.REFUSING_TRAFFIC` → `OUT_OF_SERVICE`
* 探针分组默认不展示 components 和 details，即使主配置打开了 `show-details`。
* 应用运行在 Kubernetes 平台上时即使不显式配置 `probes.enabled=true` 也会自动启用；显式配置的优先级更高。
* 如果希望探针路径不经过管理端点基础路径（例如直接暴露在主端口的 `/livez`、`/readyz`），可以配置：

```properties
management.endpoint.health.probes.add-additional-paths=true
```

或者自定义某个分组的额外路径：

```properties
management.endpoint.health.group.liveness.additional-path=server:/livez
management.endpoint.health.group.readiness.additional-path=server:/readyz
```

应用代码中可以通过 `ApplicationAvailability` 或发布 `AvailabilityChangeEvent` 改变可用性状态，例如在启动完成前拒绝流量、在应用即将关闭时切换 readiness 状态：

```java
applicationAvailability.getReadinessState();
AvailabilityChangeEvent.publish(applicationContext, ReadinessState.REFUSING_TRAFFIC);
AvailabilityChangeEvent.publish(applicationContext, LivenessState.BROKEN);
```

##### 7.2.5 自定义健康指标

实现 `HealthIndicator` 接口，通常继承 `AbstractHealthIndicator`（异常会自动转为 `DOWN` 并记录日志）：

```java
package com.example.actuatordemo;

import org.springframework.boot.actuate.health.AbstractHealthIndicator;
import org.springframework.boot.actuate.health.Health;
import org.springframework.stereotype.Component;

@Component
public class CustomServiceHealthIndicator extends AbstractHealthIndicator {

    @Override
    protected void doHealthCheck(Health.Builder builder) throws Exception {
        // 这里执行实际的健康检查逻辑，异常会被 AbstractHealthIndicator 捕获并转为 DOWN
        boolean available = checkService();
        if (available) {
            builder.up()
                    .withDetail("latency", 12)
                    .withDetail("message", "service is healthy");
        }
        else {
            builder.down().withDetail("message", "service is unreachable");
        }
    }

    private boolean checkService() {
        return true;
    }
}
```

命名规则（`HealthContributorNameFactory`）：Spring Bean 名会去掉 `HealthIndicator` 或 `HealthContributor` 后缀作为端点中的指标 ID。上面的 Bean 名为 `customServiceHealthIndicator`，对应：

```bash
curl http://localhost:8080/actuator/health/customService
# {"status":"UP","details":{"latency":12,"message":"service is healthy"}}
```

如果想自定义 ID，可以在 Bean 定义时指定名字，例如 `@Bean("myService")`。

也可以通过 `CompositeHealthContributor` 组合多个贡献者形成嵌套的健康结构：

```java
@Bean
public HealthContributor customGroup(CustomServiceHealthIndicator a, CustomServiceHealthIndicator b) {
    return CompositeHealthContributor.fromMap(Map.of("a", a, "b", b));
}
```

对应的访问路径为 `/actuator/health/customGroup/a`、`/actuator/health/customGroup/b`。

响应式编程模型下则实现 `ReactiveHealthIndicator`（返回 `Mono<Health>` 或 `Mono<HealthComponent>`），Spring Boot 会自动适配到健康注册表中。

开关控制：

```properties
# 关闭所有默认健康指标（ping、diskSpace、db 等）
management.health.defaults.enabled=false

# 关闭某个内置指标
management.health.db.enabled=false
management.health.redis.enabled=false
```

##### 7.2.6 默认内置健康指标

Spring Boot 根据 classpath 和容器中的 Bean 自动配置健康指标，常见的包括：

| 指标 ID | 条件 | 说明 |
| --- | --- | --- |
| `ping` | 总是存在 | 默认永远 `UP`，可用来做连通性检查；可用 `management.health.ping.enabled=false` 关闭 |
| `diskSpace` | 总是存在 | 检查磁盘剩余空间，默认阈值 10MB（配置 `management.health.diskspace.threshold`，单位字节；路径 `management.health.diskspace.path`） |
| `db` | 存在 `DataSource` | 执行数据库连接校验 |
| `redis` | 存在 `RedisConnectionFactory` | |
| `mongo` | 存在 `MongoClient` / 数据源 | |
| `elasticsearch` | 存在 Elasticsearch 客户端 | |
| `rabbit` / `mail` / `jms` / `ldap` / `cassandra` / `couchbase` / `neo4j` / `influxdb` / `solr` / `hazelcast` | 存在对应客户端 | 各自可通过 `management.health.<name>.enabled=false` 关闭 |

注意：`management.health.<name>.enabled` 只作用于 Spring Boot 自动配置的健康指标；自定义的 `HealthIndicator` Bean 需要通过 `@ConditionalOnProperty` 等方式自行控制是否注册。

慢指标告警：

```properties
# 健康指标执行超过该阈值（默认 10s）会打印 WARN 日志
management.endpoint.health.logging.slow-indicator-threshold=10s
```

#### 7.3 `metrics` 与 `prometheus`

`metrics` 端点基于 Micrometer（引入 `spring-boot-starter-actuator` 时会自动带入 `micrometer-core`），暴露 JVM、HTTP 请求、线程池、数据源、缓存等指标。

```bash
# 查看所有指标名
curl http://localhost:8080/actuator/metrics
# {"names":["application.ready.time","application.started.time","disk.free","jvm.memory.used",...]}

# 查看单个指标
curl http://localhost:8080/actuator/metrics/jvm.memory.used?tag=area:heap
```

返回包含测量值及可用标签：

```json
{
  "name": "jvm.memory.used",
  "description": "The amount of used memory",
  "baseUnit": "bytes",
  "measurements": [
    {"statistic": "VALUE", "value": 1.9752488E7}
  ],
  "availableTags": [
    {"tag": "id", "values": ["G1 Survivor Space", "G1 Old Gen", "G1 Eden Space"]}
  ]
}
```

标签过滤使用 `tag=key:value`，多个标签用 `&tag=...` 连续拼接（对应端点方法的 `List<String> tag` 参数）。

Prometheus 抓取需要额外引入依赖：

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

然后暴露 `prometheus` 端点：

```properties
management.endpoints.web.exposure.include=health,metrics,prometheus
```

访问 `GET /actuator/prometheus` 即可获得 Prometheus 文本格式的指标。自定义业务指标可以直接注入 `MeterRegistry`：

```java
@Component
public class OrderMetrics {

    private final Counter orderCounter;

    public OrderMetrics(MeterRegistry registry) {
        this.orderCounter = Counter.builder("orders.created")
                .description("已创建的订单数量")
                .tag("source", "web")
                .register(registry);
    }

    public void onOrderCreated() {
        this.orderCounter.increment();
    }
}
```

对应可通过 `/actuator/metrics/orders.created?tag=source:web` 查看。

#### 7.4 `loggers` 日志级别动态调整

`loggers` 端点可以在运行时查看和修改日志级别，无需重启应用。

```bash
# 查看某个 logger 的级别
curl http://localhost:8080/actuator/loggers/com.example.actuatordemo.CustomCacheEndpoint
# {"configuredLevel":null,"effectiveLevel":"INFO"}

# 修改级别为 DEBUG，成功返回 204 No Content
curl -X POST -H 'Content-Type: application/json' \
     -d '{"configuredLevel":"DEBUG"}' \
     http://localhost:8080/actuator/loggers/com.example.actuatordemo.CustomCacheEndpoint

# 再次查看
# {"configuredLevel":"DEBUG","effectiveLevel":"DEBUG"}

# 恢复为继承上级配置（configuredLevel 传 null）
curl -X POST -H 'Content-Type: application/json' \
     -d '{"configuredLevel":null}' \
     http://localhost:8080/actuator/loggers/com.example.actuatordemo.CustomCacheEndpoint
# {"configuredLevel":null,"effectiveLevel":"INFO"}
```

* `GET /actuator/loggers` 返回所有已配置的 logger、支持的级别以及日志组（`groups`）。
* `GET /actuator/loggers/{name}` 返回指定 logger；`configuredLevel` 为显式配置的级别，未显式配置时为 `null`，`effectiveLevel` 为实际生效级别。
* 写操作对应 `POST /actuator/loggers/{name}`，body 为 `{"configuredLevel":"TRACE"}`，重置时传 `null`；标准日志框架均返回 204。
* 可以配合日志组使用，例如：

```properties
logging.group.web=com.example.controller,com.example.service
```

之后可通过 `/actuator/loggers/web` 一次性调整整个组的级别。

#### 7.5 `info` 应用信息

`info` 端点的内容来自 `InfoContributor`。Spring Boot 默认提供以下贡献者：

* `env`：把 `info.*` 属性加入响应，**2.6+ 默认禁用**，需要开启：

```properties
management.info.env.enabled=true
info.app.name=actuator-demo
info.app.version=1.0.0
```

访问 `GET /actuator/info`：

```json
{"app":{"name":"actuator-demo","version":"1.0.0"}}
```

* `java` / `os`：Java 与操作系统信息，默认禁用，通过 `management.info.java.enabled=true`、`management.info.os.enabled=true` 开启。
* `build`：读取 `META-INF/build-info.properties`，由 `spring-boot-maven-plugin` 的 `build-info` goal 生成。
* `git`：读取 classpath 下的 `git.properties`（通常由 `git-commit-id-maven-plugin` 生成），`management.info.git.mode` 默认 `simple`，可改为 `full`。
* `management.info.defaults.enabled=false` 可以关闭所有默认贡献者。

自定义 `InfoContributor`：

```java
@Component
public class CustomInfoContributor implements InfoContributor {

    @Override
    public void contribute(Info.Builder builder) {
        builder.withDetail("buildTime", "2026-12-20")
               .withDetail("region", "cn-hangzhou");
    }
}
```

#### 7.6 其他常用端点

**`env` 与 `configprops`（敏感值脱敏）**

* `GET /actuator/env`：查看所有属性源及属性；`GET /actuator/env/{name}`：查看指定属性及其来源。
* `GET /actuator/configprops`：查看 `@ConfigurationProperties` 报告的配置；`GET /actuator/configprops/{prefix}`：按前缀过滤。
* 默认会对键名以 `password`、`secret`、`key`、`token` 结尾，匹配 `.*credentials.*`、`vcap_services`、`sun.java.command` 的值替换为 `******`。可以通过下面的配置追加：

```properties
management.endpoint.env.additional-keys-to-sanitize=apiKey,accessKey
management.endpoint.configprops.additional-keys-to-sanitize=apiKey
```

也可以完全覆盖默认列表：`management.endpoint.env.keys-to-sanitize=...`。

**`beans`、`conditions`、`mappings`**

* `GET /actuator/beans`：所有 Bean 及其依赖关系（无明显过滤参数，Bean 数量多时响应较大，慎用）。
* `GET /actuator/conditions`：自动配置条件评估结果（正向匹配/未匹配原因），排查“为什么某个自动配置没生效”非常有用。
* `GET /actuator/mappings`：所有请求映射（包括 Actuator 自己的映射），可用于确认端点实际路由。

**`threaddump`、`heapdump`、`logfile`**

```bash
# 获取线程栈 JSON
curl http://localhost:8080/actuator/threaddump

# 下载堆转储文件（hprof），可用 live 参数控制是否只导出存活对象
curl -OJ http://localhost:8080/actuator/heapdump
curl -OJ 'http://localhost:8080/actuator/heapdump?live=true'

# 获取日志文件内容（需要配置了日志文件路径）
curl http://localhost:8080/actuator/logfile
```

**`shutdown`**

`shutdown` 是唯一默认禁用的端点（`@Endpoint(id = "shutdown", enableByDefault = false)`），且是写操作，仅接受 `POST`：

```properties
management.endpoint.shutdown.enabled=true
management.endpoints.web.exposure.include=health,shutdown
```

```bash
curl -X POST http://localhost:8080/actuator/shutdown
# {"message":"Shutting down, bye..."}
```

生产环境一般不建议开启，或者仅允许内网访问并加认证。

**`startup`**

需要将应用的 `ApplicationStartup` 配置为 `BufferingApplicationStartup`：

```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(DemoApplication.class);
    app.setApplicationStartup(new BufferingApplicationStartup(2048));
    app.run(args);
}
```

开启后可通过 `GET /actuator/startup` 查看各启动步骤的耗时，用于分析启动慢的问题。

**`httptrace`**

Spring Boot 2.7 默认不会自动注册 `HttpTraceRepository`，需要自己提供一个 Bean：

```java
@Bean
public HttpTraceRepository httpTraceRepository() {
    return new InMemoryHttpTraceRepository();
}
```

然后配置暴露 `httptrace`，即可通过 `GET /actuator/httptrace` 查看最近的 HTTP 请求记录。可通过 `management.trace.http.include` 控制记录内容（默认 `request-headers,response-headers,errors`）。

**`caches`**

存在 `CacheManager` 时自动生效：

```bash
GET    /actuator/caches                   # 所有缓存
GET    /actuator/caches/{cache}           # 某个缓存
DELETE /actuator/caches/{cache}           # 清空某个缓存
DELETE /actuator/caches                   # 清空全部缓存（Web 扩展提供）
```

**`scheduledtasks`**

展示 `@Scheduled` 方法的信息（需要定时任务基础设施，如 `@EnableScheduling`）。

**`sessions`**

引入 Spring Session 并存在 `FindByIndexNameSessionRepository` Bean 时生效：

```bash
GET    /actuator/sessions                 # 会话列表
GET    /actuator/sessions/{sessionId}     # 会话详情
DELETE /actuator/sessions/{sessionId}     # 删除会话
```

### 八、生产环境配置建议与常见问题

#### 8.1 推荐配置示例

```yaml
management:
  server:
    port: 8081
    address: 127.0.0.1
    base-path: /manage
  endpoints:
    enabled-by-default: true
    web:
      base-path: /actuator
      exposure:
        include: health,info,metrics,prometheus,loggers
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,db,redis
    loggers:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}
```

安全建议：

* **最小暴露原则**：只暴露需要的端点，生产环境尽量不要使用 `include=*`；`env`、`configprops`、`beans`、`conditions`、`mappings`、`heapdump`、`threaddump`、`logfile`、`shutdown`、`loggers`（写操作）都属于敏感端点。
* **网络隔离**：使用 `management.server.port` 独立端口 + `management.server.address=127.0.0.1`（或内网地址），再配合防火墙/安全组/网关鉴权，避免与业务端口混在一起暴露到公网。
* **认证授权**：引入 Spring Security 后用 `EndpointRequest` 精准控制访问权限，健康检查按需放行；`show-details` 使用 `when-authorized` 并配置 `roles`。
* **JMX 安全**：如果用 JMX 暴露端点，需配置 `spring.jmx.enabled=true`，并注意 JMX 远程访问的安全（默认不开放远程 JMX，不要随意开放）。
* **注意缓存**：如为性能敏感的读端点配置了 `cache.time-to-live`，要确保能接受数据延迟。

#### 8.2 常见问题

1. **自定义端点访问返回 404？**
   默认 Web 只暴露 `health`，需要在 `management.endpoints.web.exposure.include` 中加入自定义端点的 id（或 `*`）。另外确认端点类已注册为 Spring Bean。

2. **配置了 `management.endpoint.xxx.enabled=false` 但自定义端点还能访问？**
   在 Spring Boot 2.7.18 中，`@Component` + `@Endpoint` 注册的自定义端点不经过 `@ConditionalOnAvailableEndpoint`，该开关对它不生效。改用 `@Bean` + `@ConditionalOnAvailableEndpoint`（见 5.3 节），或者使用 `@ConditionalOnProperty` 自行控制 Bean 注册。

3. **POST 写操作返回 415 Unsupported Media Type？**
   当 `@WriteOperation` 方法存在非 `@Selector` 参数时，请求的 `Content-Type` 必须匹配端点支持的媒体类型列表（`application/json` 或 `application/vnd.spring-boot.actuator.v3+json` 等）。请求时加上 `-H 'Content-Type: application/json'` 即可。

4. **请求返回 400 但看不到错误原因？**
   `MissingParametersException` / `ParameterMappingException` 会映射为 400。Spring Boot 默认 `server.error.include-message=never`，错误消息不会输出到响应体；排查时可临时设置 `server.error.include-message=always`，或查看服务端日志。

5. **`@Selector(match = Match.ALL_REMAINING)` 有什么使用限制？**
   参数需要使用 `String...` 或 `String[]`，用于捕获剩余路径段；它必须是最后一个选择器参数，且同一方法内只能有一个。

6. **为什么写操作返回 204、读操作返回 404？**
   端点方法返回 `null`（或无返回值的 `void`）时：Web 层对 `GET` 请求返回 404（认为资源不存在），对非 `GET` 请求返回 204（表示操作成功但无响应体）。需要自定义状态码时使用 `WebEndpointResponse`。

7. **独立管理端口时路径怎么拼？**
   访问路径为 `management.server.base-path` + `management.endpoints.web.base-path` + 端点路径，例如 `/manage` + `/actuator` + `/health` = `/manage/actuator/health`。`management.server.base-path` 仅在配置了独立的 `management.server.port` 时有效。

8. **为什么 `/actuator/health` 的 `details`/`components` 不显示？**
   默认 `management.endpoint.health.show-details=never`，且 `show-components` 未设置时沿用 `show-details`；设置为 `always` 或配合安全认证使用 `when-authorized` 即可。

9. **自定义端点的响应为什么是 `application/vnd.spring-boot.actuator.v3+json`？**
   这是 Actuator Web 端点默认的媒体类型，客户端发送 `Accept: application/json` 时也会匹配返回 JSON；如果需要兼容旧格式可以在请求头指定 `application/vnd.spring-boot.actuator.v2+json`。

10. **启动时报 `Found multiple extensions` 或 `Unable to map duplicate endpoint operations`？**
    同一个端点最多只能有一个 Web 扩展 Bean；同时端点与扩展、或扩展内部不能出现请求谓词（路径 + HTTP 方法 + consumes + produces）完全相同的重复操作，否则启动校验失败。

### 总结

Spring Boot Actuator 以 `Endpoint`（描述能力）和 `Exposure`（决定协议）为核心，通过一组注解即可把自定义的管理能力同时适配到 HTTP 与 JMX：

* 自定义端点：`@Endpoint` / `@WebEndpoint` + `@ReadOperation` / `@WriteOperation` / `@DeleteOperation`，使用 `@Selector`（单段）与 `@Selector(match = Match.ALL_REMAINING)`（剩余路径）映射子路径，用 `@Nullable` 标记可选参数。
* Web 扩展：`@EndpointWebExtension` 可以覆盖端点的 Web 操作或补充 Web 专属操作，常配合 `WebEndpointResponse` 精确控制状态码。
* 配置：区分“启用”和“暴露”两层，生产过程按需暴露并通过独立管理端口 + Spring Security 做好隔离。
* 内置端点：`health` 负责健康检查与 Kubernetes 探针，`metrics`/`prometheus` 负责可观测性，`loggers`、`env`、`configprops`、`beans`、`conditions`、`mappings` 等用于运行时诊断，敏感端点务必谨慎开放。
