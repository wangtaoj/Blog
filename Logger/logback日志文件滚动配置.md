### 概述

应用运行时间一长，日志文件就会不断变大。`RollingFileAppender` 在普通 `FileAppender` 的基础上增加了“滚动”能力：日志先写入一个固定的活动文件，满足条件后把活动文件归档成带日期或序号的归档文件，再按照保留策略删除过旧的归档。

logback 把滚动的两件事拆开了：

* `RollingPolicy`：决定归档文件叫什么、如何重命名、是否压缩。
* `TriggeringPolicy`：决定什么时候触发一次滚动。

如果某个 `RollingPolicy` 同时实现了 `TriggeringPolicy`，就只需要配置 `rollingPolicy` 一个元素；否则还要额外配置 `triggeringPolicy`。

本文以 logback 1.5.x 和 Spring Boot 3.x 为例。示例统一写成 `logback-spring.xml`，它由 Spring Boot 加载，支持 `<springProperty>`、`<springProfile>` 等扩展；如果项目没有使用 Spring Boot，把文件名换成 `logback.xml`，并去掉这些 Spring Boot 专有标签即可。

### 滚动相关的角色

#### RollingFileAppender

一个典型的滚动文件 Appender 结构如下：

```xml
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <!-- 活动文件：当前正在写入的文件 -->
    <file>${LOG_HOME}/app.log</file>

    <!-- 归档规则：文件名、保留数量、压缩方式等 -->
    <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
        <fileNamePattern>${LOG_HOME}/app.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
        <maxFileSize>100MB</maxFileSize>
        <maxHistory>30</maxHistory>
        <totalSizeCap>20GB</totalSizeCap>
    </rollingPolicy>

    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
        <charset>UTF-8</charset>
    </encoder>
</appender>
```

各部分的职责可以简单理解为：

| 组件 | 职责 |
| --- | --- |
| `RollingFileAppender` | 持有活动文件句柄，把日志事件交给 encoder 写出；在触发滚动时调用 `RollingPolicy` 完成归档 |
| `RollingPolicy` | 计算归档文件名、执行重命名或压缩、在滚动后触发清理 |
| `TriggeringPolicy` | 根据时间、文件大小等条件判断当前日志事件是否应该触发滚动 |
| `ArchiveRemover` | `RollingPolicy` 内部使用的清理组件，负责按 `maxHistory`、`totalSizeCap` 删除旧归档 |

`RollingFileAppender` 从 `FileAppender` 继承了 `file`、`append`、`prudent` 等属性，从 `OutputStreamAppender` 继承了 `encoder`、`immediateFlush` 等属性。

#### 常用策略对照

| 策略组合 | 滚动依据 | `fileNamePattern` 要求 | 是否自带触发 | 适用场景 |
| --- | --- | --- | --- | --- |
| `TimeBasedRollingPolicy` | 时间 | 必须包含 `%d` | 是 | 按天、按小时归档，单文件大小不敏感 |
| `SizeAndTimeBasedRollingPolicy` | 时间 + 大小 | 必须同时包含 `%d` 和 `%i` | 是 | 最常用；既按周期归档，又限制单文件大小 |
| `FixedWindowRollingPolicy` + `SizeBasedTriggeringPolicy` | 仅文件大小 | 必须包含 `%i` | 否，需单独配置触发策略 | 只保留固定数量的文件，已不推荐 |
| `TimeBasedRollingPolicy` + `SizeAndTimeBasedFNATP`（旧写法） | 时间 + 大小 | 必须同时包含 `%d` 和 `%i` | 是 | 旧版本配置；1.5.8 起 `SizeAndTimeBasedFNATP` 已更名，旧写法不再生效 |

如果项目里还能看到 `SizeAndTimeBasedFNATP`，说明配置来自旧版本。logback 1.5.8 把它更名为 `SizeAndTimeBasedFileNamingAndTriggeringPolicy`，旧配置不再生效；新项目直接使用 `SizeAndTimeBasedRollingPolicy` 即可，不需要再嵌套 `timeBasedFileNamingAndTriggeringPolicy`。

对于新项目，优先选择 `SizeAndTimeBasedRollingPolicy`：它既能按天切割，避免单个文件过大，又能通过 `maxHistory` 和 `totalSizeCap` 控制总占用。

### 按时间滚动

只按时间滚动时，使用 `TimeBasedRollingPolicy`：

```xml
<configuration>
    <property name="LOG_HOME" value="${LOG_HOME:-./logs}"/>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_HOME}/app.log</file>

        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <!-- 每天一个归档文件，并启用 gzip 压缩 -->
            <fileNamePattern>${LOG_HOME}/app.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
            <!-- 保留 30 个周期（这里是 30 天） -->
            <maxHistory>30</maxHistory>
            <!-- 所有归档文件总大小不超过 5GB -->
            <totalSizeCap>5GB</totalSizeCap>
        </rollingPolicy>

        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="FILE"/>
    </root>
</configuration>
```

这段配置的运行结果是：

| 时间 | 活动文件 | 归档文件 |
| --- | --- | --- |
| 2026-12-02 | `app.log` | 无 |
| 2026-12-03 第一条日志 | `app.log` | `app.2026-12-02.log.gz` |
| 2026-12-04 第一条日志 | `app.log` | `app.2026-12-02.log.gz`、`app.2026-12-03.log.gz` |

几个容易误解的点：

* 滚动周期由 `fileNamePattern` 中 `%d` 的格式决定。`%d{yyyy-MM-dd}` 表示按天，`%d{yyyy-MM-dd_HH}` 表示按小时。不写格式时，默认是 `yyyy-MM-dd`。
* 滚动不是定时器，而是“事件驱动”的：周期切换后的第一条日志到达时才触发归档。如果凌晨没有日志，就要等到早上第一条日志出现时才滚动；日志本身仍然会被写到正确的周期文件里。
* 压缩由文件名后缀触发。以 `.gz`、`.zip` 或 `.xz` 结尾时，logback 会在后台压缩归档文件；`.xz` 需要额外的 Tukaani XZ 库，缺少时会退化为 GZ。
* 不配置 `maxHistory` 时，logback 默认值是 `0`，表示不删除归档；Spring Boot 的默认文件 Appender 则显式配置了 `maxHistory=7`。

#### 不配置 `<file>` 会怎样

`<file>` 可以省略。省略后，活动文件的名称直接由 `fileNamePattern` 计算，例如：

```xml
<rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
    <fileNamePattern>${LOG_HOME}/app.%d{yyyy-MM-dd}.log</fileNamePattern>
</rollingPolicy>
```

这种方式下，每个周期会直接打开一个以该周期命名的新文件，不会发生“把活动文件重命名成归档文件”的动作；官方文档也说明，这种情况下如果不启用压缩，就不存在严格意义上的 rollover。

实际项目更建议显式配置 `<file>`，原因有三点：

1. 活动文件名固定，方便 `tail -f`、日志采集器和运维脚本长期跟踪。
2. 周期切换时是“重命名旧文件 + 新建活动文件”，文件句柄和目标路径更可控。
3. 跨周期重启时，logback 能根据活动文件的最后修改时间恢复周期，把旧文件归档到它原本所属的周期。

最后一点值得展开：配置了 `<file>` 且活动文件已经存在时，logback 启动时会读取它的最后修改时间，用它初始化“当前周期”。如果应用在 12 月 2 日停止、12 月 3 日启动，那么第一条日志到来时会先把 12 月 2 日的活动文件归档成 `app.2026-12-02.log.gz`，再新建活动文件。若没有配置 `<file>`，启动时只能按当前时间计算周期，旧文件就可能无法被正确归档到原来的日期。

### 按时间与大小滚动

`SizeAndTimeBasedRollingPolicy` 是最常用的策略。它先按时间分周期，再在周期内按大小切分：

```xml
<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
    <!-- %d 决定周期，%i 是周期内的文件序号 -->
    <fileNamePattern>${LOG_HOME}/app.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
    <!-- 单个文件达到 100MB 就切分 -->
    <maxFileSize>100MB</maxFileSize>
    <!-- 保留 30 个周期（30 天），不是 30 个文件 -->
    <maxHistory>30</maxHistory>
    <!-- 所有归档文件总大小不超过 20GB -->
    <totalSizeCap>20GB</totalSizeCap>
</rollingPolicy>
```

假设活动文件是 `app.log`，2026-12-02 当天已经写入了 450MB 日志，归档目录中会出现：

```text
app.2026-12-02.0.log.gz
app.2026-12-02.1.log.gz
app.2026-12-02.2.log.gz
app.2026-12-02.3.log.gz
```

`%i` 从 `0` 开始，每达到一次 `maxFileSize` 就加一；进入新的日期周期后，序号重新从 `0` 开始。

几个关键行为：

* `fileNamePattern` 中必须同时有 `%d` 和 `%i`，缺一不可。
* `maxFileSize` 默认是 `10MB`，支持字节数以及 `KB`、`MB`、`GB` 后缀。
* 大小检查发生在写入日志事件时，不是精确的硬限制。如果单条日志特别大，或者写入速度很快，文件实际大小可能略微超过 `maxFileSize`。
* 在配置了 `<file>` 或启用了压缩时，应用在同一个周期内重启后会从该周期已有归档的最大序号继续，而不是重新从 `0` 覆盖。例如当天已有 `.0`、`.1`，重启后下一次大小滚动会生成 `.2`。
* logback 1.5.8 起通过统计已写入字节数来判断大小，旧的 `checkIncrement` 配置不再需要。

#### 为什么推荐它而不是“仅按大小”

只按大小滚动的 `FixedWindowRollingPolicy` 使用固定窗口，通过不断重命名文件来保留最近 N 个文件。文件越多，重命名成本越高，而且容易出现重命名失败、多个 JVM 竞争等问题。logback 官方已经把它标记为不推荐使用，固定窗口超过 20 个时还会自动收缩到 20。

`SizeAndTimeBasedRollingPolicy` 不需要重命名整个窗口，归档文件名由时间和序号直接决定，成本更低，也更适合容器化和多实例部署。

如果确实需要“只按大小、只保留最近几个文件”，可以这样配置，但应清楚它的局限：

```xml
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_HOME}/app.log</file>

    <rollingPolicy class="ch.qos.logback.core.rolling.FixedWindowRollingPolicy">
        <fileNamePattern>${LOG_HOME}/app.%i.log.zip</fileNamePattern>
        <minIndex>1</minIndex>
        <maxIndex>5</maxIndex>
    </rollingPolicy>

    <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
        <maxFileSize>50MB</maxFileSize>
    </triggeringPolicy>

    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n</pattern>
    </encoder>
</appender>
```

它的滚动过程是：`app.log` 重命名为 `app.1.log.zip`，原来的 `app.1` 变成 `app.2`，依此类推，超过 `maxIndex` 的最旧文件被删除。`prudent` 模式不支持 `FixedWindowRollingPolicy`，多 JVM 写同一个文件时不能使用这种组合。

### fileNamePattern 的写法

`fileNamePattern` 是整个滚动配置的核心，它同时决定了归档文件的路径、名称和滚动周期。

#### 时间粒度

`%d` 的格式决定周期长度：

| 写法 | 滚动周期 | 归档示例 |
| --- | --- | --- |
| `%d{yyyy-MM-dd}` 或 `%d` | 每天 | `app.2026-12-02.log.gz` |
| `%d{yyyy-MM-dd_HH}` | 每小时 | `app.2026-12-02_15.log.gz` |
| `%d{yyyy-MM}` | 每月 | `app.2026-12.log.gz` |
| `%d{yyyy-MM-dd_HH-mm}` | 每分钟 | `app.2026-12-02_15-30.log.gz` |
| `%d{yyyy-MM-dd_HH-mm-ss}` | 每秒 | `app.2026-12-02_15-30-45.log.gz` |

按分钟、按秒的粒度只适合本地验证滚动行为，不要用于生产环境，否则会产生大量小文件，清理和采集都会变得很慢。

`%d` 还可以指定时区，例如统一使用 UTC：

```xml
<fileNamePattern>${LOG_HOME}/app.%d{yyyy-MM-dd, UTC}.log.gz</fileNamePattern>
```

容器里默认时区经常是 UTC，而运维人员按本地时间排查问题时容易对不上日期。显式指定时区，或者在部署环境中统一 `TZ`，可以减少这类歧义。

#### 多级目录和多个 `%d`

`fileNamePattern` 中的 `/` 会被当作目录分隔符，logback 会自动创建需要的目录：

```xml
<fileNamePattern>${LOG_HOME}/%d{yyyy/MM}/app.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
```

在一个 pattern 中可以使用多个 `%d`，但只有一个作为主日期标记决定滚动周期，其余的必须加上 `aux`：

```xml
<fileNamePattern>${LOG_HOME}/%d{yyyy/MM, aux}/app.%d{yyyy-MM-dd}.log.gz</fileNamePattern>
```

上面的配置按天滚动，同时把归档放到“年/月”目录下。清理归档时，如果目录已经为空，logback 也会尝试删除空目录；目录层级最多向上检查三层。

#### 几种常用组合

下面三种写法在实际项目中都比较常见。示例假设已经通过 `<property>` 或 `<springProperty>` 定义了 `APP_NAME`，未定义时回退到 `application`。

```xml
<!-- 1. 统一放到 archive 目录，文件名带日期 -->
<fileNamePattern>${LOG_HOME}/archive/${APP_NAME:-application}-%d{yyyyMMdd}.%i.log.gz</fileNamePattern>

<!-- 2. 按日期建目录，文件名只保留应用名和序号 -->
<fileNamePattern>${LOG_HOME}/%d{yyyyMMdd}/${APP_NAME:-application}.%i.log.gz</fileNamePattern>

<!-- 3. 日期目录 + 文件名日期，适合按目录和文件名双重检索 -->
<fileNamePattern>${LOG_HOME}/%d{yyyyMMdd}/${APP_NAME:-application}-%d{yyyyMMdd}.%i.log.gz</fileNamePattern>
```

这三种写法都包含 `%i`，适合配合 `SizeAndTimeBasedRollingPolicy` 使用，并需要在策略中配置 `maxFileSize`；如果只用纯时间滚动，应去掉 `%i`，改用 `TimeBasedRollingPolicy`。

| 写法 | 归档路径示例 | 特点 |
| --- | --- | --- |
| 1 | `archive/application-20261202.0.log.gz` | 所有归档在同一目录，靠文件名中的日期区分；目录被清空时也可能被移除，下次滚动时重新创建 |
| 2 | `20261202/application.0.log.gz` | 每天一个目录，目录名就是日期；文件删空后日期目录也会被删除 |
| 3 | `20261202/application-20261202.0.log.gz` | 目录和文件名都带日期，便于按路径或文件名检索；日期信息重复 |

第 3 种写法里出现了两个 `%d`。logback 允许一个 pattern 中有多个 `%d`，但只有一个作为主日期标记决定滚动周期，官方要求其余 `%d` 用 `aux` 标记。两个 `%d` 的格式和周期相同时，实际表现通常与不标 `aux` 一致；为了明确意图，可以写成：

```xml
<fileNamePattern>${LOG_HOME}/%d{yyyyMMdd, aux}/${APP_NAME:-application}-%d{yyyyMMdd}.%i.log.gz</fileNamePattern>
```

这样目录中的日期只用于组织路径，文件名中的日期作为主日期标记决定滚动周期。无论是否使用 `aux`，都建议多个 `%d` 保持相同的时间粒度；粒度不同时，滚动周期只由主 `%d` 决定，另一个日期不会单独触发滚动。

#### 压缩后缀

支持的后缀：

* `.gz`：最常用，压缩率和 CPU 开销比较平衡。
* `.zip`：需要和其他工具兼容时使用。
* `.xz`：压缩率更高，但需要引入 Tukaani XZ 库；缺少依赖时会退化为 GZ。

压缩后缀必须放在 pattern 的最末尾，`%i` 要放在后缀之前：

```text
app.%d{yyyy-MM-dd}.%i.log.gz     ✅ 正确
app.%d{yyyy-MM-dd}.%i.gz.log     ❌ 错误，.gz 不在末尾
```

压缩是异步进行的。滚动发生时，logback 先把活动文件重命名为归档文件名，再交给后台线程压缩；应用关闭时，会等待压缩和清理任务完成一小段时间。

#### pattern 与清理的耦合

清理归档时，logback 是根据当前的 `fileNamePattern` 推导文件名和目录的。也就是说：

* 只有符合当前 pattern 的文件才会被 `maxHistory`、`totalSizeCap` 管理。
* 手工改过名的文件、旧 pattern 生成的归档、其他应用写入同一目录的文件，都不会被自动删除。
* 修改 `fileNamePattern` 不会迁移旧文件，旧归档会一直留在磁盘上，需要运维手工清理或写脚本迁移。
* 路径中包含 `HOSTNAME`、Pod 名、发布时间等会变化的值时，旧路径不会被当前实例清理，详见清理机制中的坑点章节。

因此，上线前应把归档命名规则确定下来，避免频繁调整 pattern。

### 主要参数含义

| 参数 | 作用 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `file` | 活动文件路径 | 无 | 建议显式配置；省略时活动文件名由 `fileNamePattern` 计算 |
| `append` | 是否追加写 | `true` | 设为 `false` 时每次启动清空活动文件，通常不建议 |
| `prudent` | 多 JVM 安全写入同一文件 | `false` | 有较多限制，见下文 |
| `immediateFlush` | 每条日志后立即 flush | `true` | 设为 `false` 可提高吞吐，但异常退出时可能丢日志 |
| `fileNamePattern` | 归档文件名模板 | 无 | 时间策略必须含 `%d`，大小策略必须含 `%i` |
| `maxFileSize` | 单文件大小上限 | `10MB` | `SizeAndTimeBasedRollingPolicy`、`SizeBasedTriggeringPolicy` 使用 |
| `maxHistory` | 保留的周期数 | `0`（不删除） | Spring Boot 默认文件 Appender 为 `7` |
| `totalSizeCap` | 归档总大小上限 | `0`（不限制） | 必须配合 `maxHistory` 使用 |
| `cleanHistoryOnStart` | 启动时执行一次清理 | `false` | 适合短生命周期应用 |
| `minIndex` / `maxIndex` | 固定窗口的序号范围 | `1` / `7` | 仅 `FixedWindowRollingPolicy` 使用，窗口最大 20 |
| `checkIncrement` | 旧版大小统计开关 | 无 | logback 1.5.8 起不再需要 |

#### maxFileSize

`maxFileSize` 是“单个活动文件”的上限，不是总大小上限。达到上限后，`SizeAndTimeBasedRollingPolicy` 会把当前文件归档，并新建一个活动文件继续写。

它是在日志事件写入时检查的，因此不是严格的文件大小硬限制：一条超大日志、缓冲区刷新时机、异步 Appender 的队列都可能导致实际文件略大于配置值。对大多数业务日志来说，这种偏差可以接受；如果对单文件大小非常敏感，应留出一定余量。

#### maxHistory

`maxHistory` 的单位是“周期”，不是“文件数”。这是最常见的误解。

* 按天滚动时，`maxHistory=30` 表示保留最近 30 天。
* 按小时滚动时，`maxHistory=24` 表示保留最近 24 小时。
* 使用 `SizeAndTimeBasedRollingPolicy` 时，一天内可能生成 `.0`、`.1`、`.2` 等多个文件，但它们都属于同一个周期；当这一天超出保留范围时，这些文件会一起被删除。

`maxHistory=0` 表示不删除任何归档。logback 原生默认就是 `0`；Spring Boot 为了限制磁盘占用，默认配置成 `7`。

`maxHistory` 和 `totalSizeCap` 是时间类策略的参数，`FixedWindowRollingPolicy` 不使用它们，而是通过 `minIndex`、`maxIndex` 控制保留的文件数量。

#### totalSizeCap

`totalSizeCap` 限制的是“所有归档文件的总大小”，不包含当前正在写的活动文件。它必须和 `maxHistory` 一起使用：

* 如果只配置 `totalSizeCap`，没有配置 `maxHistory`，logback 会打印警告并忽略 `totalSizeCap`。
* 清理时先应用 `maxHistory`，再应用 `totalSizeCap`。也就是说，先按周期淘汰过旧文件，再在剩余文件中按总大小继续淘汰。
* 支持字节数以及 `KB`、`MB`、`GB` 后缀，`0` 表示不限制。

`totalSizeCap` 不是实时硬上限。它只在滚动时异步执行，两次滚动之间日志仍在增长，所以磁盘占用可能短暂超过配置值。要控制峰值，可以配合更细的时间粒度或更小的 `maxFileSize`，让滚动更频繁。

#### cleanHistoryOnStart

默认情况下，清理只在滚动发生时进行。如果应用每天只启动几分钟，可能永远等不到下一次滚动，旧归档就会一直堆积。把 `cleanHistoryOnStart` 设为 `true`，logback 会在 Appender 启动时先执行一次清理。

它是异步执行的，不会阻塞应用启动，但应用关闭时 logback 会等待清理任务结束，因此极端情况下可能略微延长关闭时间。

#### prudent

`prudent=true` 用于多个 JVM 同时写同一个日志文件的场景，logback 会通过文件锁串行化写入。它的限制比较多：

* `FixedWindowRollingPolicy` 不支持。
* `TimeBasedRollingPolicy` 可以使用，但不能启用压缩，并且 `<file>` 必须留空。
* 每次写入都要加锁，性能明显下降。
* 多个实例的清理任务仍可能互相竞争。

在容器化环境中，更推荐让每个实例写自己的文件，避免多个进程争抢同一个文件；但文件名或路径中如果包含 Pod 主机名，旧 Pod 的文件不会被当前实例的清理策略删除，需要由日志采集器或外部任务统一清理（见清理机制中的坑点）。

### 清理机制

#### 清理在什么时候发生

logback 的归档清理由 `ArchiveRemover` 完成，触发时机主要有两个：

1. 每次滚动完成之后。`RollingPolicy` 在归档完成后，把清理任务提交到后台线程池异步执行。
2. Appender 启动时，且 `cleanHistoryOnStart=true`。用于弥补短生命周期应用“等不到滚动”的问题。

这意味着：**没有滚动，就不会清理**。如果应用日志量很小，或者只在工作时间运行，那么按天滚动时，旧文件可能要等到下一次有日志写入、并且跨过周期边界时才会被删除。

应用正常关闭时，logback 会等待压缩和清理任务结束；如果进程被 `kill -9` 或容器被强制终止，后台任务可能没有完成，目录中可能残留未压缩完的临时文件，需要运维兜底清理。

#### maxHistory 如何删除

`maxHistory` 的清理逻辑是“按周期淘汰”：

1. 根据 `fileNamePattern` 中的主 `%d` 标记，算出每个归档所属的周期。
2. 找到比“当前周期往前 `maxHistory` 个周期”更旧的周期。
3. 删除这些周期对应的归档文件。
4. 如果归档目录因此变空，尝试删除空目录，最多向上检查三层。

对于 `SizeAndTimeBasedRollingPolicy`，同一周期内的 `.0`、`.1`、`.2` 等文件会作为一个整体处理，不会出现“只删了同一天的一部分文件”的情况。

清理只针对符合当前 `fileNamePattern` 的文件。手工改名、旧 pattern 生成的文件不会被识别，这一点在前面的 pattern 章节已经提到。

#### totalSizeCap 如何删除

`totalSizeCap` 在 `maxHistory` 之后执行，逻辑可以概括为：

1. 从当前周期开始，按周期从新到旧统计归档文件，范围大致对应 `maxHistory` 的保留区间。
2. 在每个周期内按文件从新到旧累加大小。
3. 一旦累计大小超过 `totalSizeCap`，删除当前文件以及本次扫描范围内所有更旧的归档。
4. 最终效果是优先保留最新的归档，把总大小压到上限附近。

它只统计归档文件，不统计活动文件；压缩后的归档按压缩后的实际文件大小计算。由于整个过程是异步的，而且只在滚动时触发，所以它适合做“兜底限制”，不适合当作精确的磁盘配额。

#### 一次完整的清理过程

以最复杂的 `${LOG_HOME}/%d{yyyyMMdd}/${APP_NAME:-application}-%d{yyyyMMdd}.%i.log.gz` 为例。为便于对照，这里保留两个 `%d` 的原始写法；实际配置建议按上一节给目录中的 `%d` 加上 `aux`。假设：

* 活动文件为 `${LOG_HOME}/application.log`；
* `maxHistory=7`，`totalSizeCap=10GB`；
* 每天大约产生 4GB 日志，`maxFileSize=100MB`；
* 当前时间是 2026-12-03 凌晨，12-03 的第一条日志刚刚到达。

此时目录大致如下（省略了部分日期，每天也只画出了首尾文件）：

```text
${LOG_HOME}/
├── application.log                              # 12-03 的活动文件
├── 20261125/
│   └── application-20261125.0.log.gz
├── 20261126/
│   └── application-20261126.0.log.gz
├── ...
├── 20261201/
│   ├── application-20261201.0.log.gz
│   ├── ...
│   └── application-20261201.39.log.gz
├── 20261202/
│   ├── application-20261202.0.log.gz
│   ├── ...
│   ├── application-20261202.39.log.gz
│   └── application-20261202.40.log.gz          # 12-03 第一条日志触发归档
└── 20261203/                                    # 之后按大小滚动才会产生文件
```

清理过程分三步：

1. **触发时间滚动**：12-03 的第一条日志到来时，logback 发现周期从 `20261202` 变为 `20261203`，先把 12-02 仍在活动文件中的剩余内容归档到 `${LOG_HOME}/20261202/application-20261202.40.log.gz`（序号接着 12-02 已有的 `.0`～`.39`），然后新建 12-03 的活动文件。
2. **maxHistory 清理**：清理任务以主 `%d` 解析出当前周期 `20261203`，保留最近 7 个归档周期（`20261126`～`20261202`），删除 `20261125` 及更早的文件。`20261125` 目录中的文件删完后目录变空，logback 会顺手删除这个空目录。
3. **totalSizeCap 清理**：假设 `maxHistory` 清理后，`20261126`～`20261202` 的归档合计约 28GB，超过 10GB。清理任务从最新周期开始累加：先加 `20261202` 的约 4GB，再加 `20261201` 的约 4GB，继续往前累加；当累加到 `20261130`、总量超过 10GB 时，删除当前文件及本次扫描范围内更旧的归档。最终只保留最新的一批归档，总量会向 10GB 的上限靠拢（不含 12-03 当天新产生的归档）；被删除文件所在的空目录会一并移除。由于清理按周期进行且异步执行，实际占用可能高于上限。

几个与这个复杂 pattern 相关的细节：

* 周期只看主 `%d`。多个 `%d` 最好使用相同的时间粒度；粒度不同时，路径中的另一个日期不会单独触发滚动，清理仍按主周期换算路径，容易和预期不符。
* 删除文件时，logback 是从 `fileNamePattern` 推导出目录和文件名模板，再匹配该周期内的文件；它不会递归扫描 `${LOG_HOME}` 下的所有目录，也不是按照日志文件的创建时间去挑选。在该案例中，第一次清除的周期为20261125，按照`fileNamePattern`推导出的文件名模板为`${LOG_HOME}/20261125/application-20261125.0.log.gz`，然后定位到模板文件的目录`${LOG_HOME}/20261125`，再在这个目录下查找所有满足这个格式的文件，进行删除，删除之后这个目录下没有文件了，就会顺带删除这个目录。接着再次循环下一个要清理的周期20261124。
* 活动文件 `${LOG_HOME}/application.log` 不在日期目录里，清理过程不会删除它；它由滚动负责切割。
* 如果压缩任务还没完成，`totalSizeCap` 暂时统计不到尚未改名的临时文件，实际磁盘占用可能短时高于 10GB。

#### 坑点：主机名或 Pod 名放进 pattern，旧目录会一直残留

**日志是写入共享nas盘的，这样配置是没有问题的，如果没有主机名做区分，那么多个副本会往同一个活动文件写日志，唯一的问题就是旧pod产生的日志文件需要有另外的清理手段。**

```xml
<file>${LOG_HOME}/${HOSTNAME}/${APP_NAME:-application}.log</file>
<fileNamePattern>${LOG_HOME}/${HOSTNAME}/${APP_NAME:-application}-%d{yyyyMMdd}.%i.log.gz</fileNamePattern>
```

`${HOSTNAME}` 在容器里通常就是 Pod 的主机名。每次发布，Deployment 会重建 Pod，主机名随之变化，例如从 `app-7d9f8c6b5-abcde` 变成 `app-5c4d7e8f9-xyz12`。如果运行环境里没有 `HOSTNAME`，logback 会把它替换成 `HOSTNAME_IS_UNDEFINED`，所有实例反而写进同一个目录，问题就从“旧目录不清理”变成“多个实例互相覆盖”。正常能取到主机名时，问题如下：

* 新 Pod 的 pattern 解析成 `${LOG_HOME}/app-5c4d7e8f9-xyz12/...`，清理任务只在这个新目录里按日期查找旧归档。
* 老 Pod 留下的 `${LOG_HOME}/app-7d9f8c6b5-abcde/...` 不在新 pattern 的路径里，`maxHistory` 和 `totalSizeCap` 根本不会扫描到它。
* 每次发布都会新增一个主机名目录，旧目录只增不减；即使配置了 `cleanHistoryOnStart=true` 也没用，因为它清理的仍然是当前主机名目录。
* 多副本同时运行时，每个 Pod 只清理自己的目录，`totalSizeCap` 也是按单个 Pod 的 pattern 分别计算，无法限制整个 `${LOG_HOME}` 的总量。

这与 logback 的清理设计有关：`ArchiveRemover` 不是递归扫描 `${LOG_HOME}` 后按修改时间删除，而是根据当前 `fileNamePattern` 反推出“当前周期对应的目录和文件名”，只处理能匹配上的文件。pattern 里包含易变的主机名，路径就跟着变了。

处理方式：

1. **需要 logback 自己清理时，不要把易变的主机名、Pod 名放进 `<file>` 或 `fileNamePattern`。** 使用稳定的应用级目录，例如 `${LOG_HOME}/${APP_NAME:-application}/...`。多副本场景下，让每个 Pod 写自己的本地卷或 `emptyDir`，由日志采集器统一收集，而不是共享同一个目录。

2. **确实需要按主机名分目录时，把清理交给外部机制。** 例如用 CronJob 定期清理超过 N 天的目录：

   ```bash
   # 先 dry-run 确认匹配范围，再执行删除
   find "${LOG_HOME}" -mindepth 1 -maxdepth 1 -type d -mtime +7 -print
   find "${LOG_HOME}" -mindepth 1 -maxdepth 1 -type d -mtime +7 -exec rm -rf {} +
   ```

   注意限制 `-maxdepth 1`，只删除主机名这一层目录；执行前务必确认 `${LOG_HOME}` 下没有其他重要目录。

一句话总结：`fileNamePattern` 里的每一段路径都应该是稳定的。只要路径中包含会变化的值，logback 的清理范围就会跟着变化，旧路径下的日志就脱离了保留策略。同理，`${APP_NAME}`、实例序号、发布时间等只要会变化，也会造成同样的问题。

#### 为什么磁盘会短暂超过上限

下面几种情况都会让实际占用暂时高于 `totalSizeCap`：

* 两次滚动之间日志持续增长，清理还没来得及执行。
* 压缩任务仍在后台运行，临时文件也占用磁盘。
* 清理是异步的，删除操作本身需要时间。
* 多个实例写同一个目录时，各自的清理任务可能互相看不到对方刚写入的文件。

因此，配置保留策略时应在 `totalSizeCap` 之外再留 20%～30% 的磁盘余量，并对日志目录做磁盘使用率监控。

#### 保留策略的估算

可以用一个简单公式估算归档占用：

```text
归档总量 ≈ 每个周期的日志量 × maxHistory
```

这里按未压缩的日志量估算；启用 gzip 等压缩后，实际占用会小一些。例如每天产生 5GB 日志，`maxHistory=7`，理论上最多保留约 35GB；如果再配置 `totalSizeCap=20GB`，则 `maxHistory` 先保留 7 天，随后 `totalSizeCap` 再把总量压到 20GB 左右，实际大约相当于保留 4 天。

反过来，如果只配置 `maxHistory` 而不配置 `totalSizeCap`，那么日志量突增时磁盘占用会跟着突增。生产环境通常建议两个参数都配置：

```xml
<maxHistory>30</maxHistory>
<totalSizeCap>50GB</totalSizeCap>
```

### Spring Boot 中的配置

#### 使用默认的文件 Appender

Spring Boot 默认只输出到控制台。设置 `logging.file.name` 或 `logging.file.path` 后，才会增加文件输出：

```yaml
logging:
  file:
    name: ./logs/app.log
  logback:
    rollingpolicy:
      max-file-size: 100MB
      max-history: 30
      total-size-cap: 20GB
      clean-history-on-start: true
      file-name-pattern: "./logs/app.%d{yyyy-MM-dd}.%i.log.gz"
```

`logging.file.name` 和 `logging.file.path` 的关系：

| `logging.file.name` | `logging.file.path` | 结果 |
| --- | --- | --- |
| 未设置 | 未设置 | 只输出到控制台 |
| 设置文件路径 | 未设置 | 写入指定文件，相对路径相对于工作目录 |
| 未设置 | 设置目录 | 在目录下写入 `spring.log` |
| 设置文件路径 | 设置目录 | 使用 `logging.file.name`，`logging.file.path` 被忽略 |

以 Spring Boot 3.5 为例，默认文件 Appender 等价于下面的配置（其他 3.x 版本基本一致）：

```xml
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_FILE}</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
        <fileNamePattern>${LOG_FILE}.%d{yyyy-MM-dd}.%i.gz</fileNamePattern>
        <maxFileSize>10MB</maxFileSize>
        <maxHistory>7</maxHistory>
        <totalSizeCap>0</totalSizeCap>
        <cleanHistoryOnStart>false</cleanHistoryOnStart>
    </rollingPolicy>
    <!-- encoder 省略 -->
</appender>
```

对应的属性默认值：

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `logging.logback.rollingpolicy.file-name-pattern` | `${LOG_FILE}.%d{yyyy-MM-dd}.%i.gz` | 归档文件名模板 |
| `logging.logback.rollingpolicy.max-file-size` | `10MB` | 单文件大小上限 |
| `logging.logback.rollingpolicy.max-history` | `7` | 保留 7 个周期 |
| `logging.logback.rollingpolicy.total-size-cap` | 未设置，等价于 `0` | 不限制总大小 |
| `logging.logback.rollingpolicy.clean-history-on-start` | 未设置，等价于 `false` | 启动时不清理 |

这些属性主要作用于 Spring Boot 自带的默认文件 Appender。如果项目提供了自定义的 `logback-spring.xml`，并且没有引用这些属性，那么修改 `logging.logback.rollingpolicy.*` 不会改变自定义 Appender 的行为。这一点在排查“配置了但没生效”时经常被忽略。

#### 自定义 logback-spring.xml

下面是一份比较完整、可以直接作为起点的配置，包含控制台、普通文件、错误文件，并用异步 Appender 包了一层：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <!-- 从 Spring 环境读取应用名；logback.xml 不支持该标签 -->
    <springProperty scope="context" name="APP_NAME"
                    source="spring.application.name" defaultValue="application"/>

    <property name="LOG_HOME" value="${LOG_HOME:-./logs}"/>
    <property name="LOG_PATTERN"
              value="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] [%X{traceId:-}] %logger{40} - %msg%n"/>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- 普通日志：按天 + 按大小滚动 -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_HOME}/${APP_NAME}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_HOME}/${APP_NAME}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>100MB</maxFileSize>
            <maxHistory>30</maxHistory>
            <totalSizeCap>20GB</totalSizeCap>
            <cleanHistoryOnStart>true</cleanHistoryOnStart>
        </rollingPolicy>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- 错误日志：单独保留更久，方便事后排查 -->
    <appender name="ERROR_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${LOG_HOME}/${APP_NAME}-error.log</file>
        <filter class="ch.qos.logback.classic.filter.LevelFilter">
            <level>ERROR</level>
            <onMatch>ACCEPT</onMatch>
            <onMismatch>DENY</onMismatch>
        </filter>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>${LOG_HOME}/${APP_NAME}-error.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>50MB</maxFileSize>
            <maxHistory>60</maxHistory>
            <totalSizeCap>5GB</totalSizeCap>
            <cleanHistoryOnStart>true</cleanHistoryOnStart>
        </rollingPolicy>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
            <charset>UTF-8</charset>
        </encoder>
    </appender>

    <!-- 用异步 Appender 降低磁盘抖动对业务线程的影响 -->
    <appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
        <queueSize>1024</queueSize>
        <!-- 队列剩余容量低于 20% 时，丢弃 TRACE/DEBUG/INFO 级别日志 -->
        <discardingThreshold>20</discardingThreshold>
        <!-- false：队列满时阻塞业务线程；true：宁可丢日志也不阻塞 -->
        <neverBlock>false</neverBlock>
        <appender-ref ref="FILE"/>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="ASYNC_FILE"/>
        <appender-ref ref="ERROR_FILE"/>
    </root>
</configuration>
```

几点说明：

* `APP_NAME` 来自 `spring.application.name`，如果应用没有配置，则使用 `application`。
* `LOG_HOME` 可以通过 JVM 参数或环境变量覆盖，例如 `-DLOG_HOME=/var/log/myapp`。
* 错误日志使用 `LevelFilter` 只接收 `ERROR`，同时保留更长的 `maxHistory`；如果磁盘紧张，可以只保留一个文件 Appender，通过日志平台的过滤条件查看错误。
* `AsyncAppender` 能减少业务线程等待磁盘的时间，但它不保证日志不丢失。进程被强制终止时，队列里未写出的日志会丢失；对审计类日志应慎用，或把 `neverBlock` 设为 `false` 并接受写入阻塞。
* 使用自定义配置后，`logging.file.name` 不会再自动决定 `<file>`。如果希望继续使用 Spring Boot 的属性，可以把 `<file>` 写成 `${LOG_FILE:-${LOG_HOME}/${APP_NAME}.log}`，或者直接引用 `LOGBACK_ROLLINGPOLICY_*` 系统属性。

### 常见误区与排查

#### 配置后没有生成归档文件

按顺序检查：

1. 滚动周期是否真的到了。当天写的日志要等到第二天第一条日志到来才归档。
2. 配置文件名是否正确。Spring Boot 优先加载 `logback-spring.xml`，其次才是 `logback.xml`；如果设置了 `logging.config`，则只加载指定文件。
3. `fileNamePattern` 是否包含必要的 `%d`、`%i`。缺少时 logback 通常会在启动阶段直接报错，状态日志里能看到具体原因。
4. 是否被自定义 Appender 覆盖。项目里可能存在多个 `RollingFileAppender`，真正生效的不是你以为的那个。
5. 打开 logback 内部状态日志，查看解析和启动过程中的警告。

#### 旧日志没有被删除

常见原因：

* `maxHistory` 没有配置，或者配置成了 `0`。
* 只配置了 `totalSizeCap`，没有配置 `maxHistory`，导致 `totalSizeCap` 被忽略，启动日志里通常会有警告。
* 应用一直没有发生滚动，清理任务没有机会执行。
* `fileNamePattern` 改过了，旧文件不再匹配当前 pattern。
* 运行用户对归档目录没有删除权限，或者目录被挂载为只读。
* 清理是异步的，刚滚动完立刻查看可能还没删完。

#### 单文件超过了 maxFileSize

`maxFileSize` 是事件写入时检查的软限制，不是文件系统的硬配额。以下情况会导致超出：

* 单条日志非常大，一次写入就跨过了阈值。
* 异步 Appender 队列中积压了大量日志，短时间内集中刷盘。
* 多个进程同时写同一个文件，各自都认为还没到阈值。

如果必须严格限制单文件大小，应结合日志量调小 `maxFileSize`，并留出余量；不要指望它精确到字节。

#### 多实例写同一个日志目录

多个 Pod 或主机挂载同一个日志目录时，可能出现：

* 多个进程同时写同一个活动文件，内容交错。
* 多个进程同时执行滚动和清理，互相重命名、删除对方的文件。
* `totalSizeCap` 统计不准确，因为各自只看到自己扫描到的文件。

一种做法是让每个实例写独立的文件，例如在文件名中加入实例标识：

```xml
<file>${LOG_HOME}/${APP_NAME}-${HOSTNAME}.log</file>
<fileNamePattern>${LOG_HOME}/${APP_NAME}-${HOSTNAME}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
```

但 `${HOSTNAME}` 在 Deployment 中会随 Pod 重建而变化，logback 的 `maxHistory`、`totalSizeCap` 只会清理当前 Pod 的文件，旧 Pod 的文件会留在目录里。因此：

* 如果依赖 logback 清理，应使用不会变化的实例标识，例如 StatefulSet 的有序 Pod 名或固定的实例编号；扩缩容产生的旧实例文件仍建议由外部任务清理。
* 更常见的做法是每个 Pod 使用自己的 `emptyDir` / 本地盘，由日志采集器统一收集，保留策略交给采集器。
* 如果多个实例共享同一个持久目录，不要让 logback 既按 `${HOSTNAME}` 分文件，又指望它清理整个目录。

不要轻易依赖 `prudent` 模式解决多实例问题，它的限制和性能代价都不小。

#### 与 logrotate 混用

logback 自己已经负责滚动和清理时，不要再让 logrotate 对同一个活动文件做 `rename`。logback 持有的是旧文件的句柄，外部重命名后它仍会往旧 inode 写，直到进程重启，表现为“新文件没有日志、磁盘空间不释放”。

如果确实需要 logrotate 统一管理，可以：

* 关闭 logback 的滚动策略，只保留普通文件输出，并让 logrotate 使用 `copytruncate`；或者
* 完全使用 logback 滚动，logrotate 只负责采集和压缩之外的运维动作。

两者选其一，不要同时管理同一批文件。

#### 时区导致归档日期不对

容器默认时区通常是 UTC，而业务和运维可能按本地时间理解“今天”。如果日志在本地时间 00:30 被归档成前一天的日期，通常不是滚动失效，而是时区差异。

处理方式：

* 在部署环境中显式设置 `TZ`。
* 在 `%d` 中指定时区，例如 `%d{yyyy-MM-dd, UTC}` 或 `%d{yyyy-MM-dd, GMT+8}`。
* 统一日志平台、应用和运维脚本的时区口径。

#### 磁盘空间没有释放

如果删除了日志文件但 `df` 显示空间没有下降，通常是仍有进程持有已删除文件的句柄。可以用下面的命令排查：

```bash
lsof +L1 /path/to/logs
```

对于 logback，活动文件本身不会被清理策略删除；如果磁盘告警来自活动文件，应检查单个文件是否过大、`maxFileSize` 是否生效，以及是否有异常大量的日志输出。

### 验证配置是否生效

在测试环境可以用很短的时间粒度和很小的文件大小快速验证：

```xml
<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
    <fileNamePattern>${LOG_HOME}/test.%d{yyyy-MM-dd_HH-mm-ss}.%i.log.gz</fileNamePattern>
    <maxFileSize>1KB</maxFileSize>
    <maxHistory>2</maxHistory>
    <totalSizeCap>1MB</totalSizeCap>
</rollingPolicy>
```

连续写入一些日志，然后观察目录：

```bash
ls -lh logs/
find logs -name 'test.*.gz' | sort
du -sh logs/
```

应该能看到按秒命名的归档、按 `%i` 递增的序号，以及超过 `maxHistory` 后被删除的旧文件。验证完成后记得恢复生产配置，按秒滚动只适合验证。

如果行为不符合预期，可以临时打开 logback 的内部状态输出：

```xml
<configuration debug="true">
    <!-- ... -->
</configuration>
```

或者启动时加上 `-Dlogback.debug=true`。logback 会打印配置文件解析、Appender 启动、清理任务等信息，常见的“`totalSizeCap` 被忽略”“文件无法删除”等问题都能在状态日志里看到线索。生产环境不要长期开启 `debug`，否则会产生大量状态输出。

### 小结

logback 的滚动配置可以按下面的顺序理解和落地：

1. 选择策略：大多数场景使用 `SizeAndTimeBasedRollingPolicy`，同时按时间和大小滚动。
2. 设计 `fileNamePattern`：`%d` 决定周期，`%i` 决定周期内的文件序号，`.gz` 等后缀决定是否压缩。
3. 配置保留：`maxHistory` 按周期保留，`totalSizeCap` 按总大小兜底；两者配合使用，避免磁盘被日志占满。
4. 关注清理时机：清理只在滚动时发生，短生命周期应用开启 `cleanHistoryOnStart`。
5. 明确边界：`totalSizeCap` 不是实时硬上限，`maxFileSize` 不是精确大小限制，多实例不要随意共享同一个活动文件。
6. 验证和监控：用短周期配置验证行为，上线后监控日志目录的磁盘使用率，并定期检查归档是否符合预期。

### 参考资料

* [logback 官方文档：Rolling file](https://logback.qos.ch/manual/appenders-rolling.html)
* [Spring Boot 官方文档：Logging](https://docs.spring.io/spring-boot/reference/features/logging.html)
