> redis 6.2

### 概述

Redis 主从复制解决了数据冗余和读扩展，但主节点挂了之后，从节点不会自动变成主节点，客户端也不知道该连谁。Sentinel（哨兵）就是在这个背景下出现的：它持续监控主从节点，在主节点故障时自动选主、切换，并把新的主节点地址告诉客户端。

本文分三部分：

1. 用 Docker Compose 搭一套「一主两从 + 三个哨兵」的环境，并演练一次真实的故障转移；
2. 拆解 Sentinel 的监控、自动发现、客观下线、选主和故障转移流程；
3. 配置 Spring Boot + Lettuce 连接 Sentinel，并跟踪一条命令从客户端到 Redis 服务端的完整路径。

### 一、Docker Compose 搭建一主两从三哨兵

#### 1.1 目标架构

| 角色 | 容器名（服务名） | 容器端口 | 宿主机端口 | 说明 |
| --- | --- | --- | --- | --- |
| 主节点 | `redis-6391` | 6391 | 6391 | 可读可写 |
| 从节点 1 | `redis-6392` | 6392 | 6392 | 只读，复制主节点数据 |
| 从节点 2 | `redis-6393` | 6393 | 6393 | 只读，复制主节点数据 |
| 哨兵 1 | `redis-sentinel-26379` | 26379 | 26379 | 监控主从，参与投票 |
| 哨兵 2 | `redis-sentinel-26380` | 26380 | 26380 | 监控主从，参与投票 |
| 哨兵 3 | `redis-sentinel-26381` | 26381 | 26381 | 监控主从，参与投票 |

三个哨兵、`quorum = 2`：任意一个哨兵挂掉，剩下两个仍能达成客观下线并完成选主；如果只剩一个哨兵，既达不到 quorum，也凑不够多数票，故障转移不会发生。这是生产上建议部署奇数个（3、5）哨兵的原因。

```text
                    +-------------------+
                    |    Sentinel 1     |
                    |    :26379         |
                    +---------+---------+
                              |
        PING / INFO / PUBLISH __sentinel__:hello
                              |
+-------------+      +--------+--------+      +-------------+
| Replica 1   |<-----|     Master      |----->|  Replica 2  |
| :6393       |      |     :6391       |      |  :6392      |
+-------------+      +-----------------+      +-------------+
                              ^
                    +---------+---------+
                    |  Sentinel 2/3     |
                    |  :26380 / :26381  |
                    +-------------------+
```

哨兵之间不需要互相配置地址，它们通过主从节点上的 `__sentinel__:hello` 频道自动发现对方，后面原理部分会详细展开。

#### 1.2 目录结构

```text
redis-sentinel/
├── docker-compose.yml
├── 6391/
│   ├── conf/redis.conf
│   └── data/
├── 6392/
│   ├── conf/redis.conf
│   └── data/
├── 6393/
│   ├── conf/redis.conf
│   └── data/
├── sentinel-26379/
│   └── conf/sentinel.conf
├── sentinel-26380/
│   └── conf/sentinel.conf
└── sentinel-26381/
    └── conf/sentinel.conf
```

**`conf` 和 `data` 分开挂载是有意的：哨兵和 Redis 在故障转移时都会执行 `CONFIG REWRITE` 改写配置文件，必须让配置所在目录可写、可 `rename`。如果只挂载单个文件（例如 `./sentinel.conf:/etc/redis/sentinel.conf`），`CONFIG REWRITE` 会因为无法替换挂载点而失败**。

#### 1.3 Redis 主从配置

清理脚本clean.sh

```bash
rm -rf 6391/*
rm -rf 6392/*
rm -rf 6393/*
rm -rf sentinel-26379/*
rm -rf sentinel-26380/*
rm -rf sentinel-26381/*
```

自动化脚本createConfig.sh

```bash
port=6391
conf_dir=./${port}/conf
conf_file=${conf_dir}/redis.conf
log_dir=./${port}/logs
if [ ! -d ${conf_dir} ]; then
    mkdir -p ${conf_dir}
fi
if [ ! -d ${log_dir} ]; then
    mkdir -p ${log_dir}
fi
if [ -f ${conf_file} ]; then
    rm -f ${conf_file}
fi
touch ${conf_file}
cat  << EOF > ${conf_file}
bind 0.0.0.0
port 6391
requirepass 123456
# 从节点复制时使用的密码；主节点被降级为从节点后也会用到
masterauth 123456
dir /data
logfile /logs/redis.log
appendonly yes

# 作为从节点时只读，作为主节点时该参数无效，任然可写
# 主节点也要增加该配置, 避免发生主从切换后还能进行写操作
replica-read-only yes

# 声明自己的公网地址, 否则主节点获取到从节点地址是容器ip
# sentinel从监视的主节点发送INFO replication命令时获取到的从节点ip就是容器ip了
# 发生主从切换后, 客户端从sentinel获取到的新主节点ip也是容器ip, 导致网络不通
replica-announce-ip host.docker.internal
replica-announce-port 6391
EOF

for port in $(seq 6392 6393); 
do
    conf_dir=./${port}/conf
    conf_file=${conf_dir}/redis.conf
    log_dir=./${port}/logs
    if [ ! -d ${conf_dir} ]; then
        mkdir -p ${conf_dir}
    fi
    if [ ! -d ${log_dir} ]; then
        mkdir -p ${log_dir}
    fi
    if [ -f ${conf_file} ]; then
        rm -f ${conf_file}
    fi
    touch ${conf_file}
    cat  << EOF > ${conf_file}
bind 0.0.0.0
port ${port}
requirepass 123456
# 从节点复制时使用的密码；主节点被降级为从节点后也会用到
masterauth 123456
dir /data
logfile /logs/redis.log
appendonly yes

# 指定主节点
replicaof host.docker.internal 6391
# 作为从节点时只读，作为主节点时该参数无效，任然可写
replica-read-only yes

# 声明自己的公网地址, 否则主节点获取到从节点地址是容器ip
# sentinel从监视的主节点发送INFO replication命令时获取到的从节点ip就是容器ip了
# 发生主从切换后, 客户端从sentinel获取到的新主节点ip也是容器ip, 导致网络不通
replica-announce-ip host.docker.internal
replica-announce-port ${port}
EOF
done

for port in $(seq 26379 26381); 
do
    conf_dir=./sentinel-${port}/conf
    conf_file=${conf_dir}/sentinel.conf
    log_dir=./sentinel-${port}/logs
    if [ ! -d ${conf_dir} ]; then
        mkdir -p ${conf_dir}
    fi
    if [ ! -d ${log_dir} ]; then
        mkdir -p ${log_dir}
    fi
    if [ -f ${conf_file} ]; then
        rm -f ${conf_file}
    fi
    touch ${conf_file}
    cat  << EOF > ${conf_file}
bind 0.0.0.0
port ${port}
requirepass 123456
dir /data
logfile /logs/sentinel.log
appendonly yes

# 宣告当前sentinel节点自己的外部访问地址
sentinel announce-ip host.docker.internal
sentinel announce-port ${port}

# 允许解析主机名, 在 monitor可以使用hostname
sentinel resolve-hostnames yes
# 向客户端宣告主机名（域名），而不是解析后的 IP
sentinel announce-hostnames yes

# mymaster是主节点逻辑名，客户端必须使用同名(sentinel集群可以监视多个主节点)
# 主节点ip不用使用服务名, 应使用公网ip或域名, 写的这个地址就是sentinel给客户端的地址
# 2为quorum参数, 是判定客观下线所需的最小哨兵数
sentinel monitor mymaster host.docker.internal 6391 2
# Redis 节点有密码时，哨兵也要能认证
sentinel auth-pass mymaster 123456

# 主观下线判定时间，默认值30秒
sentinel down-after-milliseconds mymaster 5000
# 故障转移超时，默认值180秒
sentinel failover-timeout mymaster 60000
EOF
done
```

主节点配置

```properties
bind 0.0.0.0
port 6391
requirepass 123456
# 从节点复制时使用的密码；主节点被降级为从节点后也会用到
masterauth 123456
dir /data
logfile /logs/redis.log
appendonly yes

# 作为从节点时只读，作为主节点时该参数无效，任然可写
# 主节点也要增加该配置, 避免发生主从切换后还能进行写操作
replica-read-only yes

# 声明自己的公网地址, 否则主节点获取到从节点地址是容器ip
# sentinel从监视的主节点发送INFO replication命令时获取到的从节点ip就是容器ip了
# 发生主从切换后, 客户端从sentinel获取到的新主节点ip也是容器ip, 导致网络不通
replica-announce-ip host.docker.internal
replica-announce-port 6391
```

从节点配置(6392)

```properties
bind 0.0.0.0
port 6392
requirepass 123456
# 从节点复制时使用的密码；主节点被降级为从节点后也会用到
masterauth 123456
dir /data
logfile /logs/redis.log
appendonly yes

# 指定主节点
replicaof host.docker.internal 6391
# 作为从节点时只读，作为主节点时该参数无效，任然可写
replica-read-only yes

# 声明自己的公网地址, 否则主节点获取到从节点地址是容器ip
# sentinel从监视的主节点发送INFO replication命令时获取到的从节点ip就是容器ip了
# 发生主从切换后, 客户端从sentinel获取到的新主节点ip也是容器ip, 导致网络不通
replica-announce-ip host.docker.internal
replica-announce-port 6392
```

从节点配置(6393)

```properties
bind 0.0.0.0
port 6393
requirepass 123456
# 从节点复制时使用的密码；主节点被降级为从节点后也会用到
masterauth 123456
dir /data
logfile /logs/redis.log
appendonly yes

# 指定主节点
replicaof host.docker.internal 6391
# 作为从节点时只读，作为主节点时该参数无效，任然可写
replica-read-only yes

# 声明自己的公网地址, 否则主节点获取到从节点地址是容器ip
# sentinel从监视的主节点发送INFO replication命令时获取到的从节点ip就是容器ip了
# 发生主从切换后, 客户端从sentinel获取到的新主节点ip也是容器ip, 导致网络不通
replica-announce-ip host.docker.internal
replica-announce-port 6393
```

关键配置说明：

| 配置 | 作用 |
| --- | --- |
| `requirepass` | 客户端连接密码 |
| `masterauth` | 从节点向主节点复制时使用的密码；主节点被降级后也依赖它 |
| `replicaof` | 指定主节点地址 |
| `replica-read-only` | 从节点默认只读，防止误写，作为主节点时该参数是无效的，任然可以进行写操作 |
| `replica-announce-ip` | 从节点通过该属性告诉主节点「我的对外地址是什么」，主节点的 `INFO replication` 会原样带出，哨兵据此发现从节点 |
| `replica-announce-port` | 同上，声明对外端口 |

`replica-announce-ip` 虽然名字里带 `ip`，但 Redis 只是把它当作字符串上报；写 hostname 的前提是哨兵开启 `resolve-hostnames yes`，否则哨兵无法解析。

**为什么主节点也要配 `replica-announce-ip`？**

故障转移后，原来的主节点会被哨兵降级为从节点。如果它没有配置 `replica-announce-ip`，主节点 `INFO` 里看到的就是它的容器 IP；下一次这个节点再被选为主节点时，哨兵返回给客户端的地址也会是容器 IP，宿主机上的客户端就连不上了。给所有节点都配置固定 hostname，可以保证任意节点在「主 → 从 → 主」之间切换后，对外地址始终稳定。

#### 1.4 Sentinel 配置

```properties
bind 0.0.0.0
port 26379
requirepass 123456
dir /data
logfile /logs/sentinel.log
appendonly yes

# 宣告当前sentinel节点自己的外部访问地址
sentinel announce-ip host.docker.internal
sentinel announce-port 26379

# 允许解析主机名, 在 monitor可以使用hostname
sentinel resolve-hostnames yes
# 向客户端宣告主机名（域名），而不是解析后的 IP
sentinel announce-hostnames yes

# mymaster是主节点逻辑名，客户端必须使用同名(sentinel集群可以监视多个主节点)
# 主节点ip不用使用服务名, 应使用公网ip或域名, 写的这个地址就是sentinel给客户端的地址
# 2为quorum参数, 是判定客观下线所需的最小哨兵数
sentinel monitor mymaster host.docker.internal 6391 2
# Redis 节点有密码时，哨兵也要能认证
sentinel auth-pass mymaster 123456

# 主观下线判定时间，默认值30秒
sentinel down-after-milliseconds mymaster 5000
# 故障转移超时，默认值180秒
sentinel failover-timeout mymaster 60000
```

`sentinel-2`、`sentinel-3` 的配置完全一样，只改 `port` 以及`sentinel announce-port`为 `26380`、`26381`。

关键配置说明：

| 配置 | 作用 |
| --- | --- |
| sentinel announce-ip                             | 暴露哨兵节点自己的对外地址，否则是容器ip                     |
| sentinel announce-port                           | 同上，声明对外端口                                           |
| sentinel resolve-hostnames                       | 允许解析主机名，sentinel monitor命令，从节点暴露的对外地址可以使用主机名，而不仅仅只是ip |
| sentinel announce-hostnames                      | 对外暴露主机名，如果不设置，即便主节点、从节点、哨兵节点对外暴露的是主机名，也会解析变成具体的ip，重写到sentinel.conf配置文件中，客户端拿到的就是ip了。 |
| `sentinel monitor <name> <host> <port> <quorum>` | 监控主节点，`quorum` 是判定客观下线所需的最小哨兵数          |
| `sentinel auth-pass`                             | 哨兵连接 Redis 主从节点时使用的密码                          |
| `sentinel down-after-milliseconds`               | 超过该时间收不到有效 PING 回复，就标记主观下线               |
| `sentinel failover-timeout`                      | 故障转移相关超时；也用于限制选举超时                         |
| `sentinel parallel-syncs`                        | 故障转移后，同时向新主节点发起同步的从节点数量               |

**为啥需要配置 `sentinel announce-ip`**

Spring Boot 默认使用的 Lettuce 客户端在初始化和拓扑刷新时，并不会死守配置文件里写的 Sentinel 列表，而是会动态更新它。如果没有在每个 `sentinel.conf` 中配置 `sentinel announce-ip` 和 `sentinel announce-port`，一个sentinel节点 返回给 Lettuce 的其他 Sentinel 地址全都是**容器内网 IP**。

#### 1.5 docker-compose.yml

```yaml
services:
  redis-6391:
    image: redis:6.2
    container_name: redis-6391
    ports:
      - 6391:6391
    volumes:
      # 需要挂载整个配置目录, 因为主从切换时会发送配置重写(新建文件->重命名方式)
      - ./6391/conf:/etc/redis
      - ./6391/data:/data
      - ./6391/logs:/logs
    command: ["redis-server", "/etc/redis/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-sentinel:
        aliases:
          - redis-6391

  redis-6392:
    image: redis:6.2
    container_name: redis-6392
    ports:
      - 6392:6392
    volumes:
      # 需要挂载整个配置目录, 因为主从切换时会发送配置重写(新建文件->重命名方式)
      - ./6392/conf:/etc/redis
      - ./6392/data:/data
      - ./6392/logs:/logs
    command: ["redis-server", "/etc/redis/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    depends_on:
      - redis-6391
    networks:
      redis-sentinel:
        aliases:
          - redis-6392

  redis-6393:
    image: redis:6.2
    container_name: redis-6393
    ports:
      - 6393:6393
    volumes:
      # 需要挂载整个配置目录, 因为主从切换时会发送配置重写(新建文件->重命名方式)
      - ./6393/conf:/etc/redis
      - ./6393/data:/data
      - ./6393/logs:/logs
    command: ["redis-server", "/etc/redis/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    depends_on:
      - redis-6391
    networks:
      redis-sentinel:
        aliases:
          - redis-6393

  redis-sentinel-26379:
    image: redis:6.2
    container_name: redis-sentinel-26379
    ports:
      - 26379:26379
    volumes:
      - ./sentinel-26379/conf:/etc/redis
      - ./sentinel-26379/data:/data
      - ./sentinel-26379/logs:/logs
    # 注意是sentinel.conf，不是redis.conf, 并且以哨兵模式运行
    # 另外需要挂载整个配置目录，因为运行期间sentinel节点会修改配置文件，保存运行状态(非原地修改，新建新文件然后重命名)
    command: ["redis-server", "/etc/redis/sentinel.conf", "--sentinel"]
    environment:
      - TZ=Asia/Shanghai
    depends_on:
      - redis-6391
      - redis-6392
      - redis-6393
    networks:
      redis-sentinel:
        aliases:
          - redis-sentinel-26379

  redis-sentinel-26380:
    image: redis:6.2
    container_name: redis-sentinel-26380
    ports:
      - 26380:26380
    volumes:
      - ./sentinel-26380/conf:/etc/redis
      - ./sentinel-26380/data:/data
      - ./sentinel-26380/logs:/logs
    # 注意是sentinel.conf，不是redis.conf, 并且以哨兵模式运行
    # 另外需要挂载整个配置目录，因为运行期间sentinel节点会修改配置文件，保存运行状态(非原地修改，新建新文件然后重命名)
    command: ["redis-server", "/etc/redis/sentinel.conf", "--sentinel"]
    environment:
      - TZ=Asia/Shanghai
    depends_on:
      - redis-6391
      - redis-6392
      - redis-6393
    networks:
      redis-sentinel:
        aliases:
          - redis-sentinel-26380

  redis-sentinel-26381:
    image: redis:6.2
    container_name: redis-sentinel-26381
    ports:
      - 26381:26381
    volumes:
      - ./sentinel-26381/conf:/etc/redis
      - ./sentinel-26381/data:/data
      - ./sentinel-26381/logs:/logs
    # 注意是sentinel.conf，不是redis.conf, 并且以哨兵模式运行
    # 另外需要挂载整个配置目录，因为运行期间sentinel节点会修改配置文件，保存运行状态(非原地修改，新建新文件然后重命名)
    command: ["redis-server", "/etc/redis/sentinel.conf", "--sentinel"]
    environment:
      - TZ=Asia/Shanghai
    depends_on:
      - redis-6391
      - redis-6392
      - redis-6393
    networks:
      redis-sentinel:
        aliases:
          - redis-sentinel-26381

networks:
  redis-sentinel:
    name: redis-sentinel
    driver: bridge

```

`depends_on` 只保证启动顺序，不保证进程已经可以接受请求。哨兵启动时如果主节点还没准备好也没关系，它会持续解析地址并重试。

#### 1.6 宿主机的 hosts 配置

在本文这套配置下，哨兵返回给客户端的主节点地址是 `host.docker.internal:6391` 这样的 hostname，而不是容器 IP。Spring Boot 应用通常跑在宿主机上，宿主机必须能解析这些名字。在 `hosts` 中追加：

```text
127.0.0.1 host.docker.internal
```

这里使用`host.docker.internal`这个域名而不是宿主机ip，是因为如果宿主机ip变了，需要重新修改redis配置，并且`host.docker.internal`这个域名在容器内部会自动解析成宿主机ip。

**哨兵只负责告诉客户端「主节点是谁」，真正的数据连接由客户端直接建立；如果宿主机解析不了哨兵返回的 hostname，就会出现能连上哨兵，但连不上 Redis的现象。**

#### 1.7 启动

```bash
docker compose up -d
docker compose ps
```

查看哨兵日志

```bash
docker compose logs -f sentinel-26379
```

正常情况下会看到类似输出：

```text
+sentinel <runid> 172.28.0.x 26379 @ mymaster redis-master 6379
+slave slave redis-replica-1:6380 @ mymaster redis-master 6379
+slave slave redis-replica-2:6381 @ mymaster redis-master 6379
+monitor master mymaster redis-master 6379 quorum 2
```

看到 `+monitor`、两个 `+slave`、以及 `+sentinel`，说明自动发现已经完成。

#### 1.8 启动成功后改写后的sentinel.conf

```properties
bind 0.0.0.0
port 26379
requirepass "123456"
dir "/data"
logfile "/logs/sentinel.log"
appendonly yes

# 宣告当前sentinel节点自己的外部访问地址
sentinel announce-ip "host.docker.internal"
sentinel announce-port 26379

# 允许解析主机名, 在 monitor可以使用hostname
sentinel resolve-hostnames yes
# 向客户端宣告主机名（域名），而不是解析后的 IP
sentinel announce-hostnames yes

# mymaster是主节点逻辑名，客户端必须使用同名(sentinel集群可以监视多个主节点)
# 主节点ip不用使用服务名, 应使用公网ip或域名, 写的这个地址就是sentinel给客户端的地址
# 2为quorum参数, 是判定客观下线所需的最小哨兵数
sentinel monitor mymaster host.docker.internal 6391 2
# Redis 节点有密码时，哨兵也要能认证
sentinel auth-pass mymaster 123456

# 主观下线判定时间：演示用 5 秒，生产通常 30 秒
sentinel down-after-milliseconds mymaster 5000
# 故障转移超时：演示用 10 秒，生产通常 180 秒
sentinel failover-timeout mymaster 10000
# Generated by CONFIG REWRITE
user default on #8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92 ~* &* +@all
sentinel myid 7cdacee67e38181881fbc8d16f143bbbb6db85bf
sentinel config-epoch mymaster 0
sentinel leader-epoch mymaster 0
sentinel current-epoch 0
sentinel known-sentinel mymaster host.docker.internal 26381 6845167cf44d6063c7d792977d26ef64734ed753
sentinel known-sentinel mymaster host.docker.internal 26380 b853b1d82105722ee85e35caf75927fff3c599fa
sentinel known-replica mymaster host.docker.internal 6392
sentinel known-replica mymaster host.docker.internal 6393
```

可以看到会记录所有的从节点信息以及其它哨兵节点信息。

#### 1.9 客户端通过连接其中一个哨兵接口能稳定连接redis节点的关键配置

哨兵节点：通过sentinel announce-ip 宿主机地址、sentinel announce-port 宿主机端口

从节点：通过replica-announce-ip 宿主机地址、replica-announce-port 宿主机端口

主节点：通过哨兵sentinel monitor命令监视主节点时写宿主机地址

如果上面的地址写的是宿主机的主机名(域名)，需要在所有哨兵节点配置文件中增加下面两个配置，用来支持域名形式

sentinel resolve-hostnames yes

sentinel announce-hostnames yes

否则客户端从sentinel中获取主节点地址时拿到主节点容器ip，网络不通导致连接失败。

从节点增加replica-announce-ip、replica-announce-port是因为故障转移时，从节点会变成主节点，不写这两个配置，故障转移后客户端拿到的地址就变成了容器ip了。

哨兵节点增加sentinel announce-ip、sentinel announce-port是因为客户端可以只指定任意一个哨兵节点，通过这个哨兵节点就可以拿到其它哨兵节点信息，当前哨兵节点挂了，还可以使用获取到的其它哨兵节点获取主节点地址，从而保证高可用。

#### 1.10 验证主从与哨兵

**查看主从复制状态**

```bash
docker compose exec redis-6391 \
  redis-cli -p 6391 --no-auth-warning -a 123456 info replication
  
docker compose exec redis-6392 \
  redis-cli -p 6392 --no-auth-warning -a 123456 info replication
  
docker compose exec redis-6393 \
  redis-cli -p 6393 --no-auth-warning -a 123456 info replication
```

主节点应看到：

```text
role:master
connected_slaves:2
slave0:ip=host.docker.internal,port=6393,state=online,offset=18373,lag=0
slave1:ip=host.docker.internal,port=6392,state=online,offset=18373,lag=0
master_repl_offset:18373
```

从节点应看到：

```text
role:slave
master_host:host.docker.internal
master_port:6391
```

**查看哨兵视角**

```bash
# 查看主节点信息
docker compose exec redis-sentinel-26379 \
  redis-cli -p 26379 --no-auth-warning -a 123456 sentinel master mymaster
# 查看从节点信息
docker compose exec redis-sentinel-26379 \
  redis-cli -p 26379 --no-auth-warning -a 123456 sentinel replicas mymaster
# 查看哨兵节点信息
docker compose exec redis-sentinel-26379 \
  redis-cli -p 26379 --no-auth-warning -a 123456 sentinel sentinels mymaster
# 查看主节点地址信息
docker compose exec redis-sentinel-26379 \
  redis-cli -p 26379 --no-auth-warning -a 123456 sentinel get-master-addr-by-name mymaster
```

`SENTINEL MASTER mymaster` 的关键字段应类似：

```text
 1) "name"
 2) "mymaster"
 3) "ip"
 4) "host.docker.internal"
 5) "port"
 6) "6391"
 7) "runid"
 8) "663969c532de89060770162e8f8bced3dc7780e1"
 9) "flags"
10) "master"
11) "link-pending-commands"
12) "0"
13) "link-refcount"
14) "1"
15) "last-ping-sent"
16) "0"
17) "last-ok-ping-reply"
18) "612"
19) "last-ping-reply"
20) "612"
21) "down-after-milliseconds"
22) "5000"
23) "info-refresh"
24) "8332"
25) "role-reported"
26) "master"
27) "role-reported-time"
28) "621081"
29) "config-epoch"
30) "0"
31) "num-slaves"
32) "2"
33) "num-other-sentinels"
34) "2"
35) "quorum"
36) "2"
37) "failover-timeout"
38) "10000"
39) "parallel-syncs"
40) "1"
```

**读写验证**

```bash
docker compose exec redis-6391 \
  redis-cli -p 6391 --no-auth-warning -a 123456 set name tom

docker compose exec redis-6392 \
  redis-cli -p 6392 --no-auth-warning -a 123456 get name
  
docker compose exec redis-6393 \
  redis-cli -p 6393 --no-auth-warning -a 123456 get name
```

从节点返回 `"tom"`，说明主从同步正常。

#### 1.11 故障转移演练

停掉主节点：

```bash
docker compose stop redis-6391
```

等待大约 10秒（`down-after-milliseconds` 5秒 + 选举和切换时间），日志里会依次出现：

```text
+sdown slave host.docker.internal:6393 host.docker.internal 6393 @ mymaster host.docker.internal 6391
+sdown master mymaster host.docker.internal 6391
+odown master mymaster host.docker.internal 6391 #quorum 2/2
+new-epoch 1
+try-failover master mymaster host.docker.internal 6391
+vote-for-leader 7cdacee67e38181881fbc8d16f143bbbb6db85bf 1
b853b1d82105722ee85e35caf75927fff3c599fa voted for 7cdacee67e38181881fbc8d16f143bbbb6db85bf 1
6845167cf44d6063c7d792977d26ef64734ed753 voted for 7cdacee67e38181881fbc8d16f143bbbb6db85bf 1
+elected-leader master mymaster host.docker.internal 6391
+failover-state-select-slave master mymaster host.docker.internal 6391
+selected-slave slave host.docker.internal:6392 host.docker.internal 6392 @ mymaster host.docker.internal 6391
+failover-state-send-slaveof-noone slave host.docker.internal:6392 host.docker.internal 6392 @ mymaster host.docker.internal 6391
+failover-state-wait-promotion slave host.docker.internal:6392 host.docker.internal 6392 @ mymaster host.docker.internal 6391
+promoted-slave slave host.docker.internal:6392 host.docker.internal 6392 @ mymaster host.docker.internal 6391
+failover-state-reconf-slaves master mymaster host.docker.internal 6391
+failover-end master mymaster host.docker.internal 6391
+switch-master mymaster host.docker.internal 6391 host.docker.internal 6392
+slave slave host.docker.internal:6393 host.docker.internal 6393 @ mymaster host.docker.internal 6392
+slave slave host.docker.internal:6391 host.docker.internal 6391 @ mymaster host.docker.internal 6392
+sdown slave host.docker.internal:6393 host.docker.internal 6393 @ mymaster host.docker.internal 6392
+sdown slave host.docker.internal:6391 host.docker.internal 6391 @ mymaster host.docker.internal 6392
```

不同版本的日志字段可能略有差异，关键是 `+sdown → +odown → +elected-leader → +promoted-slave → +switch-master` 这条链路。

查看新的主节点：

```bash
docker compose exec redis-sentinel-26379 \
  redis-cli -p 26379 -a 123456 sentinel get-master-addr-by-name mymaster
```

结果类似：

```text
1) "host.docker.internal"
2) "6392"
```

再确认原从节点已经变成主节点：

```bash
docker compose exec redis-6392 \
  redis-cli -p 6392 -a 123456 info replication
```

应看到：

```text
role:master
connected_slaves:1
slave0:ip=host.docker.internal,port=6393,state=online,offset=14000,lag=1
```

原主节点重新启动：

```bash
docker compose start redis-6391
```

哨兵会把它当作新主节点下的从节点管理。发现它仍以 master 角色启动后，哨兵会发送 `REPLICAOF` 将其降级；等几秒再查看：

```bash
docker compose exec redis-6391 \
  redis-cli -p 6391 -a 123456 info replication
```

应看到：

```text
role:slave
master_host:host.docker.internal
master_port:6392
```

也可以手动触发一次故障转移：

```bash
docker compose exec redis-sentinel-26379 \
  redis-cli -p 26379 -a 123456 sentinel failover mymaster
```

这条命令不等待主节点真的挂掉，适合演练和验证客户端切换逻辑。

#### 1.12 故障转移超时或失败

**当故障转移（Failover）超时后，当前这次故障转移会被判定为失败并中止，Sentinel 会释放锁并等待下一轮重新选举**。

一旦主节点被判定为客观下线（ODOWN）并选出领头 Sentinel（Leader）开始执行切换，如果未能在 `failover-timeout` 时间内完成完整流程，就会触发超时。

- **本次切换中止**：领头 Sentinel 会放弃本次故障转移，向日志写入 `+failover-abort-not-elected` 或 `-failover-abort-race` / `-failover-abort-slave-timeout` 等状态。
- **状态回滚或半成品状态**：
  - 如果超时发生在**选举出新主节点之前**（例如所有从节点都不可用或同步进度太落后），集群维持原状（无可用主节点，写请求持续报错）。
  - 如果超时发生在**新主节点已晋升、但剩余从节点切换超时**（例如配置了 `parallel-syncs` 同步太慢，或网络卡顿），**新主节点依然生效并正常提供服务**，但未及时完成切换的从节点会暂时停留在未同步状态，直到 Sentinel 后续的周期性巡检重新下发 `REPLICAOF` 指令将其拉回正轨。
- **冷却期与重新发起**：
  - Sentinel 不会立刻无限死循环重试，而是会等待 **`2 * failover-timeout`**（默认 6 分钟）的冷却时间。
  - 如果冷却期过后，原主节点依然处于下线状态，Sentinel 会重新发起新一轮的领头选举和故障转移。

#### 1.13 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 日志出现 `Sentinel was not able to save the new configuration on disk` | 单文件挂载导致 `CONFIG REWRITE` 无法替换文件 | 挂载整个 `conf` 目录，而不是单个配置文件 |
| 能连上哨兵，应用却报连接超时 | 宿主机无法解析哨兵返回的 hostname | 配置 `/etc/hosts`，或让应用也运行在 Docker 网络内 |
| 主节点挂了但一直不切换 | 存活哨兵数小于 quorum，或凑不够多数票 | 保证至少 3 个哨兵分散部署，`quorum` 设为 2 |
| 哨兵日志报 `NOAUTH` | Redis 有密码，哨兵没配 `auth-pass` | 配置 `sentinel auth-pass mymaster <password>` |
| 重启后拓扑回不到初始状态 | 故障转移后配置文件已被改写 | 这是预期行为；需要重置时恢复原始 conf 并清空 data |
| 从节点一直 `master_link_status:down` | 从节点 `masterauth` 与主节点密码不一致 | 统一 `requirepass` / `masterauth` |

### 二、Sentinel 原理与自动发现

#### 2.1 Sentinel 是什么

Sentinel 本身也是一个 Redis 进程，只是以 `--sentinel` 模式启动。它不存储业务数据，主要做四件事：

1. 监控：持续检查主节点、从节点和其他哨兵是否存活；
2. 通知：通过 Pub/Sub 把故障、切换等事件推送给客户端和运维系统；
3. 自动故障转移：主节点不可用时，选出一个从节点提升为主节点，并让其他从节点改跟新主节点；
4. 配置提供者：客户端通过哨兵查询当前主节点地址。

哨兵**不是代理**。客户端从哨兵拿到主节点地址后，直接和 Redis 主节点建立连接，业务命令不经过哨兵。哨兵只负责监控、通知、服务发现和故障转移。

每个哨兵在内存里维护三张表：

| 表 | 内容 |
| --- | --- |
| masters | 被监控的主节点，包括地址、`quorum`、配置纪元、从节点列表、其他哨兵列表 |
| replicas（旧称 slaves） | 主节点下的从节点，包括地址、复制偏移量、优先级、在线状态 |
| sentinels | 监控同一个主节点的其他哨兵，包括地址、runid、最后通信时间、投票信息 |

这些信息最终会通过 `CONFIG REWRITE` 持久化到 `sentinel.conf` 中，重启后可以恢复。

#### 2.2 三个周期任务

哨兵对每个被监控实例（主节点、从节点）都会建立两条连接：一条命令连接，一条 Pub/Sub 连接。之后按固定周期执行：

| 周期 | 动作 | 作用 |
| --- | --- | --- |
| 每 1 秒 | `PING` | 判断实例是否存活；收到 `PONG`、`LOADING`、`MASTERDOWN` 都算有效回复 |
| 每 10 秒 | `INFO` | 获取角色、主从关系、复制偏移量、从节点列表等 |
| 每 2 秒 | `PUBLISH __sentinel__:hello ...` | 向其他哨兵广播自己的存在和当前主节点配置 |

当从节点所属的主节点进入 ODOWN/故障转移，或者从节点与主节点断开时，哨兵会把该从节点的 `INFO` 频率从 10 秒提高到 1 秒，以便及时掌握复制状态。

这三个周期分别对应三个常量：`sentinel_ping_period = 1000ms`、`sentinel_info_period = 10000ms`、`sentinel_publish_period = 2000ms`。

#### 2.3 自动发现流程

自动发现分三条线：发现主节点、发现从节点、发现其他哨兵。

##### 2.3.1 发现主节点

哨兵启动时读取 `sentinel monitor mymaster host.docker.internal 6391 2`：

1. 解析 host.docker.internal 得到主节点地址；
2. 建立命令连接和 Pub/Sub 连接；
3. 在 Pub/Sub 连接上订阅 `__sentinel__:hello`；
4. 开始周期性地 `PING`、`INFO`、`PUBLISH`。

主节点是唯一需要显式配置的实例。从节点和其他哨兵都是自动发现的。

##### 2.3.2 发现从节点

哨兵每 10 秒向主节点发送 `INFO replication`，解析类似下面的行：

```text
slave0:ip=host.docker.internal,port=6392,state=online,offset=12345,lag=0
slave1:ip=host.docker.internal,port=6393,state=online,offset=12344,lag=0
```

如果这个从节点还不在自己的 `replicas` 表里，就创建一条记录，然后主动连接它，继续发送 `PING`/`INFO`，并通过它 `INFO` 里的 `master_host`、`master_port` 校验它确实在复制当前主节点。

##### 2.3.3 发现其他哨兵

这是 Sentinel 最巧妙的设计：**哨兵之间不需要在配置里互相列出地址**。

每个哨兵每 2 秒向主节点和所有从节点发布一条 HELLO 消息：

```text
PUBLISH __sentinel__:hello \
  "<sentinel_ip>,<sentinel_port>,<sentinel_runid>,<current_epoch>,<master_name>,<master_ip>,<master_port>,<master_config_epoch>"
```

消息共 8 个字段：

| 下标 | 字段 | 含义 |
| --- | --- | --- |
| 0 | sentinel_ip | 发送方哨兵地址 |
| 1 | sentinel_port | 发送方哨兵端口 |
| 2 | sentinel_runid | 发送方哨兵的唯一 ID |
| 3 | current_epoch | 发送方当前纪元 |
| 4 | master_name | 监控的主节点逻辑名 |
| 5 | master_ip | 发送方认为的主节点地址 |
| 6 | master_port | 发送方认为的主节点端口 |
| 7 | master_config_epoch | 发送方记录的主节点配置纪元 |

所有哨兵都在主从节点的 `__sentinel__:hello` 频道上订阅，所以一条 HELLO 会被同频道的所有订阅者收到。收到消息后：

1. 如果 `master_name` 不是自己监控的主节点，直接丢弃；
2. 如果发送方 runid 不在自己的 `sentinels` 表里，新增一条记录，并建立连接；
3. 如果发送方的 `current_epoch` 更大，更新本地当前纪元；
4. 如果发送方的 `master_config_epoch` 更大且主节点地址不同，说明对方掌握了更新的主节点配置，于是更新主节点地址，并触发 `+switch-master` 事件。

```text
Sentinel A                 Master/Replica                 Sentinel B / C
    |                           |                              |
    |-- PUBLISH hello --------->|                              |
    |                           |--- 转发给 hello 订阅者 ------>|
    |<-- PUBLISH hello -----------------------------------------|
    |                           |                              |
    |   收到 HELLO：新增 sentinel 记录、比较 epoch、更新主节点   |
```

因为 HELLO 是发到主节点和所有从节点上的，所以即使某个从节点被提升为主节点，或者原主节点被降级，哨兵之间仍然能通过任意存活实例交换信息。

##### 2.3.4 配置纪元（config epoch）

配置纪元是一个逻辑时钟，用来判断「谁的主节点配置更新」。

- 正常情况下，主节点的配置纪元保持不变；
- 每次故障转移成功后，新主节点的配置纪元会递增；
- 哨兵在 HELLO 中携带 `master_config_epoch`，低纪元的哨兵会接受高纪元的配置；
- 如果两个哨兵在分区期间各自认为不同的主节点，恢复通信后纪元更高的一方胜出，另一方更新自己的配置。

这解决了网络分区后「多个哨兵各执一词」的问题。纪元信息同样会写入 `sentinel.conf`。

#### 2.4 主观下线 SDOWN

哨兵每秒向实例发送 `PING`。如果在 `down-after-milliseconds` 内没有收到有效回复，就把该实例标记为**主观下线**（Subjectively Down，SDOWN）：

```text
+sdown master mymaster redis-6391 6391
```

注意：

- 这是单个哨兵的本地判断，不代表集群共识；
- 对主节点来说，SDOWN 只是第一步，还需要其他哨兵确认才能进入 ODOWN；
- 对从节点来说，SDOWN 意味着这个从节点不会被选为新主节点。

有效回复包括 `PONG`、`LOADING`、`MASTERDOWN`。如果实例正在加载 RDB/AOF，回复 `LOADING` 不算下线；`MASTERDOWN` 表示从节点暂时连不上主节点，也算有效回复。

#### 2.5 客观下线 ODOWN

当哨兵认为主节点 SDOWN 后，会向其他哨兵询问：「你也认为这个主节点挂了吗？」

```text
SENTINEL is-master-down-by-addr <master_ip> <master_port> <current_epoch> <runid>
```

参数说明：

- `master_ip`、`master_port`：待检查的主节点地址；
- `current_epoch`：请求方的当前纪元；
- `runid`：如果该哨兵正在竞选故障转移 leader，传自己的 runid 请求投票；否则传 `*`，表示只询问下线状态、不要求投票。

回复是一个三元组：

```text
1) 是否认为下线（1/0）
2) 投票给谁（runid 或 *）
3) 对方记录的投票纪元
```

当至少有 `quorum` 个哨兵（包括自己）都认为主节点 SDOWN 时，主节点进入**客观下线**（Objectively Down，ODOWN）：

```text
+odown master mymaster redis-master 6379 #quorum 2/2
```

这里要区分两个数字：

| 概念 | 作用 |
| --- | --- |
| `quorum` | 判定 ODOWN 所需的最小哨兵数，配置在 `sentinel monitor` 里 |
| majority | 选举故障转移 leader 所需的多数票，等于「已知哨兵总数 / 2 + 1」 |

只有 ODOWN 才可能触发故障转移。`SENTINEL ckquorum mymaster` 可以检查当前配置是否还能达到 quorum 和多数票。

#### 2.6 选举故障转移 leader

多个哨兵可能同时发现主节点挂了，但同一时间只能有一个哨兵执行故障转移。Sentinel 使用类似 Raft 的投票机制选举 leader：

1. 某个哨兵进入 ODOWN 后，把 `current_epoch` 加一，发起新一轮选举；
2. 它向其他哨兵发送 `SENTINEL is-master-down-by-addr`，并带上自己的 runid，请求投票；
3. 每个哨兵在每个纪元里只能投一票，先到先得；
4. 候选者需要同时满足两个条件：
   - 获得「已知哨兵总数 / 2 + 1」的多数票；
   - 票数不少于 `quorum`；
5. 如果选举超时（`min(10 秒, failover-timeout)`）仍没有 leader，就进入新纪元重试。

例如 3 个哨兵、`quorum = 2`：

- 至少 2 个哨兵存活才能选出 leader；
- 只剩 1 个哨兵时，既达不到 quorum，也凑不够 2 票，故障转移不会发生。

选举成功后，leader 负责后续的从节点选择、提升和配置传播。其他哨兵不会重复执行故障转移，而是等待 leader 通过 HELLO 广播新配置。

#### 2.7 选择新主节点

leader 从主节点的从节点列表里挑选一个，过滤和排序规则如下。

过滤掉：

- 处于 SDOWN / ODOWN 的；
- 连接断开的；
- 最近 `5 * ping_period` 内没有有效响应的；
- `replica-priority` 为 0 的（表示不参与选主）；
- `INFO` 过旧、`master_link_down_time` 过长的。

剩下的按以下顺序排序，取第一个：

1. `replica-priority` 更小（默认 100）；
2. 复制偏移量 `slave_repl_offset` 更大（数据更新）；
3. runid 字典序更小。

所以，如果希望某台从节点优先成为主节点，可以把它的 `replica-priority` 调小；如果某台从节点只做备份、永远不应被提升，把 `replica-priority` 设为 0。

#### 2.8 故障转移的完整流程

leader 选出新主节点后，执行以下步骤：

1. 向被选中的从节点发送 `REPLICAOF NO ONE`，让它停止复制并成为主节点；
2. 等待该节点的 `INFO` 中 `role:master`；
3. 向其他从节点发送 `REPLICAOF <new_master_host> <new_master_port>`，让它们改跟新主节点；
4. 受 `parallel-syncs` 限制，多个从节点分批切换，避免同时不可读；
5. leader 更新本地主节点地址，把配置纪元加一；
6. 通过 HELLO 向其他哨兵广播新配置；
7. 其他哨兵收到更高纪元后更新主节点地址；
8. 向客户端发布 `+switch-master` 事件；
9. 原主节点恢复后，哨兵发现它仍以主节点角色运行，执行 `REPLICAOF` 把它降级为从节点。

客户端收到的事件格式类似：

```text
+switch-master mymaster redis-6391 6391 redis-6392 6392
```

含义是：`mymaster` 的主节点从 `redis-6391:6391` 切换到了 `redis-6392:6392`。

#### 2.9 客户端如何感知切换

哨兵模式下的客户端一般做两件事：

1. **连接时查询主节点**：连接任意一个哨兵，执行 `SENTINEL get-master-addr-by-name mymaster`，拿到主节点地址后直连主节点；
2. **订阅切换事件**：在哨兵连接上 `PSUBSCRIBE *`，监听 `+switch-master`、`+sdown`、`+odown`、`+slave` 等事件；收到切换事件后重新查询主节点并重建连接。

Sentinel 本身不转发业务命令，所以客户端必须自己处理「连接失效 → 重新发现 → 重连」的逻辑。Lettuce 已经把这套逻辑封装好了，下一部分会展开。

#### 2.10 一致性与边界

Sentinel 解决的是高可用和自动选主，不解决强一致性问题：

- Redis 主从复制是异步的。主节点返回 `OK` 时，数据可能还没到从节点；主节点突然宕机，未同步的写会丢失。
- 网络分区时，旧主节点可能仍然接受写入；哨兵在新主节点上完成切换后，旧主节点恢复会被降级，期间写入旧主节点的数据可能丢失。
- `min-replicas-to-write` 可以降低丢数据风险，但会牺牲可用性。
- 哨兵部署要跨机器、跨机架，避免主节点和多数哨兵一起故障。
- 哨兵有 TILT 模式：如果事件循环被阻塞超过约 2 秒（例如系统时间跳变、机器过载），哨兵会进入 TILT 状态 30 秒，暂停故障转移决策，避免误判。

### 三、Spring Boot + Lettuce 连接 Sentinel

#### 3.1 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<!-- 可选：需要连接池时引入，版本由 Spring Boot 管理 -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

Spring Boot 3.x 默认使用 Lettuce 作为 Redis 客户端。只要类路径上有 `commons-pool2`，Lettuce 连接池默认就会启用；也可以通过 `spring.data.redis.lettuce.pool.enabled=false` 显式关闭。

#### 3.2 application.yml

```yaml
spring:
  data:
    redis:
      database: 0
      # Redis 数据节点的密码
      password: 123456
      # 建立tcp连接的超时时间, lettuce默认是10秒
      connect-timeout: 3s
      # 同步模式的命令超时时间, lettuce默认是1分钟, 需要注意
      timeout: 5s

      sentinel:
        # 必须和 sentinel monitor 里的名字完全一致
        master: mymaster
        # 哨兵地址列表，不是 Redis 节点地址
        nodes:
          - 127.0.0.1:26379
          - 127.0.0.1:26380
          - 127.0.0.1:26381
        # 如果哨兵本身也配置了 requirepass，需要单独设置
        password: 123456

      lettuce:
        shutdown-timeout: 200ms
        # 读操作也从主节点读取, 可设置读从节点, 打开后会启用 Lettuce 的 MasterReplica 拓扑刷新
        # Spring Boot 3.5.x才支持通过application.yml进行配置
        # read-from: UPSTREAM
        pool:
          enabled: true
          max-active: 20
          max-idle: 10
          min-idle: 5
          # 获取连接的最大等待时间
          max-wait: 3000
          # 空闲对象回收线程的运行间隔, 不设置min-idle参数无效
          time-between-eviction-runs: 30s
```

几个容易配错的点：

| 配置 | 说明 |
| --- | --- |
| `sentinel.master` | 必须和 `sentinel monitor` 的第一个参数一致，否则客户端查不到主节点 |
| `sentinel.nodes` | 填哨兵地址；不是 `6379/6380/6381` 这些 Redis 节点地址 |
| `password` | Redis 数据节点的密码，对应 `requirepass` |
| `sentinel.password` | 哨兵自身的密码；哨兵没有配 `requirepass` 时不要填 |
| `timeout` | 建议显式设置，避免故障转移期间命令长时间阻塞 |
| `read-from` | 默认不配置，所有读写都走主节点；只有显示设置后才会启用 Lettuce 的 MasterReplica 拓扑刷新，读写分离和哨兵事件监听 |

`read-from`：从 Spring Boot 3.5.0 才支持从 application.yml 中配置；低于 3.5 的版本可以用 Java 配置设置，见 3.3。

| 配置值（支持短横线或大写） | 别名 / 旧称                 | 读取路由策略说明                                             |
| -------------------------- | --------------------------- | ------------------------------------------------------------ |
| **`UPSTREAM`**             | `master`（旧称，仍兼容）    | **默认值**。仅从当前主节点（Master）读取，保证强一致性。     |
| **``UPSTREAM_PREFERRED``** | `master-preferred`          | 优先从主节点读取；仅当主节点不可用时，才降级从从节点读取。   |
| **`REPLICA`**              | `slave`（已废弃）           | 仅从从节点（Replica）读取；若无可用从节点则读取报错。        |
| **`REPLICA_PREFERRED`**    | `slave-preferred`（已废弃） | **最常用读写分离策略**。优先从从节点读取；若没有可用的从节点，则回退到主节点读取。 |
| **`ANY`**                  | 无                          | 从集群或主从拓扑中的**任意节点**（包括主节点和从节点）读取。 |
| **`ANY_REPLICA`**          | 无                          | 从集群或主从拓扑中的**任意从节点**读取。                     |
| **`LOWEST_LATENCY`**       | `nearest`（别名）           | 根据拓扑刷新时的延迟统计，从**网络延迟最低的节点**（主或从）读取。 |

#### 3.3 Java 配置

大部分场景只用 YAML 就够了。如果需要更细的客户端参数，可以注册 `LettuceClientOptionsBuilderCustomizer`：

```java
import io.lettuce.core.ClientOptions;
import org.springframework.boot.autoconfigure.data.redis.LettuceClientOptionsBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RedisConfig {

    @Bean
    public LettuceClientOptionsBuilderCustomizer lettuceClientOptionsCustomizer() {
        return builder -> builder
                // 断线自动重连
                .autoReconnect(true)
                // 断线期间直接拒绝命令，交给上层快速失败和重试
                .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS);
    }
}
```

`LettuceClientOptionsBuilderCustomizer` 是 Spring Boot 3.4 引入的。更早的版本可以使用 `LettuceClientConfigurationBuilderCustomizer`：

```java
@Bean
public LettuceClientConfigurationBuilderCustomizer lettuceCustomizer() {
    return builder -> builder.clientOptions(ClientOptions.builder()
            .autoReconnect(true)
            .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS)
            .build());
}
```

注意：在 `LettuceClientConfigurationBuilderCustomizer` 里直接设置 `clientOptions` 会覆盖 Spring Boot 已经根据 `connect-timeout` 构建好的选项，需要自行补齐；3.4+ 优先使用 `LettuceClientOptionsBuilderCustomizer`。

**低于 3.5 的版本：用 Java 配置设置 `read-from`**

`read-from` 属于 `LettuceClientConfiguration`，不属于 `ClientOptions`，所以不能用 `LettuceClientOptionsBuilderCustomizer` 设置。Spring Boot 3.5.0 之前，可以注册 `LettuceClientConfigurationBuilderCustomizer`：

```java
import io.lettuce.core.ReadFrom;
import org.springframework.boot.autoconfigure.data.redis.LettuceClientConfigurationBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RedisReadFromConfig {

    @Bean
    public LettuceClientConfigurationBuilderCustomizer readFromCustomizer() {
        return builder -> builder.readFrom(ReadFrom.UPSTREAM);
    }
}
```

这段配置在 Spring Boot 2.x 和 3.0~3.4 都可以用（Spring Boot 2.x 的 YAML 前缀是 `spring.redis`，3.x 是 `spring.data.redis`）。效果与 3.5.0+ 在 YAML 里配置 `spring.data.redis.lettuce.read-from` 相同：Spring Data Redis 会改走 Lettuce 的 `MasterReplica` 路径，启用 `SentinelTopologyRefresh`，读命令按 `ReadFrom` 策略路由。

几个注意点：

- `ReadFrom` 的常量与 YAML 取值对应：`UPSTREAM`、`UPSTREAM_PREFERRED`、`REPLICA`、`REPLICA_PREFERRED`、`ANY`、`ANY_REPLICA`、`LOWEST_LATENCY`。
- 只增加 `readFrom` 不会影响 Spring Boot 已经根据 YAML 构建好的超时、连接池等设置。
- 3.5.0+ 如果同时在 YAML 和 Java 里配置，YAML 先应用、customizer 后执行，最终以 Java 配置为准。
- 如果只是想让读写都走主节点、同时让客户端订阅哨兵事件，可以设置为 `ReadFrom.UPSTREAM`。只要 `readFrom` 非空，Spring Data Redis 就会走 `MasterReplica` 路径。

#### 3.4 最小验证代码

```java
@Service
public class RedisSentinelDemo {

    private final StringRedisTemplate redisTemplate;

    public RedisSentinelDemo(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
    }

    public void write(String key, String value) {
        redisTemplate.opsForValue().set(key, value);
    }

    public String read(String key) {
        return redisTemplate.opsForValue().get(key);
    }
}
```

```java
@SpringBootTest
class RedisSentinelDemoTest {

    @Autowired
    private RedisSentinelDemo demo;

    @Test
    void writeThenRead() {
        demo.write("name", "tom");
        assertThat(demo.read("name")).isEqualTo("tom");
    }
}
```

#### 3.5 启动时：Lettuce 如何通过哨兵找到主节点

Spring Boot 启动阶段的调用链大致如下：

```text
application.yml
  └─ RedisProperties（spring.data.redis.*）
      └─ RedisConnectionDetails / RedisSentinelConfiguration（master=mymaster, sentinels=[...]）
          └─ LettuceConnectionFactory
              └─ RedisClient（RedisURI 带 sentinelMasterId 和哨兵列表）
```

真正建立连接是懒加载的，第一次执行 Redis 命令时发生：

1. `LettuceConnectionFactory#getConnection()` 获取原生 Lettuce 连接；
2. `RedisClient` 发现 `RedisURI` 里配置了哨兵，进入 `lookupRedis` 分支；
3. 按配置顺序依次尝试连接哨兵，直到有一个可用；
4. 在哨兵连接上执行：

```text
SENTINEL get-master-addr-by-name mymaster
```

5. 哨兵返回主节点地址，例如 `host.docker.internal:6391`；
6. lettuce解析主机名得到具体ip地址
7. 与主节点建立 TCP 连接，执行握手：

```text
HELLO 3 AUTH default 123456
CLIENT SETINFO lib-name lettuce
CLIENT SETINFO lib-ver 6.5.x
```

Lettuce 6.x 默认使用 RESP3，所以握手是 `HELLO 3`；如果服务端不支持，会回退到 RESP2 的 `AUTH`/`PING` + `CLIENT SETNAME`。配置了 `spring.data.redis.client-name` 时，`HELLO` 会带上 `SETNAME <client-name>`；`SELECT` 只在 `database != 0` 时发送。

8. 连接建立后，Spring Data Redis 默认把它作为共享原生连接复用。后续普通命令不再查询哨兵，直接走这条连接。

如果配置了 `spring.data.redis.lettuce.read-from`，Spring Data Redis 会改走 Lettuce 的 `MasterReplica` 路径，启动流程略有不同：

```text
MasterReplica.connect
  └─ SentinelConnector
      ├─ SentinelTopologyProvider
      │   ├─ SENTINEL MASTER mymaster
      │   └─ SENTINEL REPLICAS mymaster
      └─ SentinelTopologyRefresh
          ├─ 连接所有哨兵
          └─ PSUBSCRIBE *
```

它会同时拿到主节点和从节点列表，并为每个哨兵建立 Pub/Sub 连接，监听 `+switch-master`、`+sdown`、`+odown`、`+slave` 等事件。收到拓扑变化后刷新节点列表，读命令再按 `ReadFrom` 策略路由。

#### 3.6 运行时：一条 SET 命令的完整路径

以 `redisTemplate.opsForValue().set("name", "tom")` 为例：

```text
业务代码
  └─ RedisTemplate#opsForValue().set(...)
      ├─ StringRedisSerializer 把 key/value 序列化成 byte[]
      └─ RedisTemplate#execute(RedisCallback)
          └─ LettuceConnectionFactory#getConnection()
              └─ LettuceConnection（默认使用共享的原生连接）
                  └─ LettuceStringCommands#set(...)
                      └─ LettuceInvoker.from(RedisStringAsyncCommands::set, ...)
                          └─ StatefulRedisConnection#sync().set(...)
                              └─ LettuceAsyncCommands
                                  └─ RedisCommandBuilder 构造 SET 命令
                                      └─ CommandEncoder 编码成 RESP
                                          └─ Netty Channel.writeAndFlush(...)
```

在线路上，`SET name tom` 会被编码为 RESP 数组：

```text
*3\r\n
$3\r\nSET\r\n
$4\r\nname\r\n
$3\r\ntom\r\n
```

主节点收到后：

1. Redis 的事件循环读取并解析 RESP；
2. 在命令表中找到 `SET`，执行写入；
3. 把命令写入复制 backlog，异步发送给从节点；
4. 向客户端返回 `+OK\r\n`。

注意：主节点返回 `OK` 并不等待从节点确认。如果业务要求「至少一个从节点确认」，需要使用 `WAIT` 命令，或者在应用层接受异步复制带来的丢失窗口。

响应回到客户端的过程：

```text
Redis 主节点
  └─ TCP +OK
      └─ Netty 解码 RESP
          └─ CommandHandler 取出栈顶命令并完成 RedisFuture
              └─ 同步 API 解除阻塞
                  └─ Spring 把 OK 转成 Boolean
                      └─ RedisTemplate 返回结果
```

几个相关细节：

- **多路复用**：默认 `shareNativeConnection=true`，所有普通命令共用一条连接，Lettuce 在一条连接上流水线化发送，不需要每条命令从连接池取连接。
- **连接池**：引入 `commons-pool2` 后，连接池主要用于阻塞命令、事务、管道等需要独占连接的场景；普通命令仍然走共享连接。
- **事务**：`MULTI/EXEC` 必须使用独占连接，因为事务状态绑定在连接上。
- **阻塞命令**：`BLPOP`、`BRPOP` 等会阻塞连接，也必须使用独占连接，否则会卡住共享连接上的其他命令。
- **Pub/Sub**：使用单独的 Pub/Sub 连接，不复用普通命令连接。

`LettuceConnectionFactory` 的源码注释也明确说明了这一点：共享连接用于普通操作，`LettuceConnectionProvider` 只为阻塞和事务操作选择连接。

#### 3.7 故障转移时客户端会发生什么

分两种情况。

**情况一：应用没有配置 `read-from`（默认）**

客户端走的是「连接/重连时查询主节点 + 普通连接」的路径。平时命令直接发到主节点，连接上不订阅哨兵事件。

主节点故障后客户端能切换，通常有两个触发源：

1. 主节点进程真的挂了，TCP 连接断开；
2. 旧主节点还活着，但 Sentinel 在把它降级为从节点时，并不是只发一条 `SLAVEOF`，而是发一个事务：

```text
MULTI
SLAVEOF <new_master> <port>
CONFIG REWRITE
CLIENT KILL TYPE normal
CLIENT KILL TYPE pubsub
EXEC
```

其中 `CLIENT KILL` 会主动踢掉旧主节点上的普通客户端和 Pub/Sub 客户端，迫使它们重连并重新查询主节点（Redis 源码注释称之为 ask-master-on-reconnection 协议）；另外，`SLAVEOF` 本身也会断开阻塞在 `BLPOP`/`BRPOP` 上的客户端。因此即使旧主没有宕机，已经建立的连接也会被断开。

两条路径最终都落到 `ConnectionWatchdog`：

1. 连接进入 `channelInactive`；
2. `ConnectionWatchdog` 触发自动重连；
3. 重连时重新执行 `socketAddressSupplier`，再次向哨兵查询主节点地址；
4. 拿到新主节点地址后建立新连接；
5. 断线期间命令的处置取决于 `DisconnectedBehavior`：
   - `DEFAULT`：自动重连开启时接受（缓冲）命令；
   - `REJECT_COMMANDS`：立即拒绝，交给上层重试；
   - `ACCEPT_COMMANDS`：始终接受，风险较高。

`ConnectionWatchdog` 的重连是按物理连接独立进行的：共享连接、Pub/Sub 连接、连接池里的每条连接都会各自重新向哨兵查询一次主节点地址。连接池较大时，故障转移瞬间会对哨兵产生多次查询，这是正常现象。

这里有两个容易被忽略的边界。

**旧主与哨兵网络隔离，但客户端仍能连上旧主。** 哨兵既发不出 `SLAVEOF`，也发不出 `CLIENT KILL`，旧主会继续以主节点身份接受写入。此时哨兵已经在别处提升了新主节点，旧主上的写命令不会报错，却会在分区恢复、旧主被降级后丢失——这是典型的脑裂场景。

**旧主被 Sentinel 以外的方式降级。** 例如运维人员手工执行 `REPLICAOF`，只会触发 Redis 自己的降级逻辑，不会附带 Sentinel 的 `CLIENT KILL`。此时旧主上的 TCP 连接仍然存活，写命令会返回：

```text
READONLY You can't write against a read only replica
```

普通连接不会因为这条错误自动切换；单纯重试同一条共享连接仍然会打到旧节点，需要主动让连接重建（例如调用 `LettuceConnectionFactory#resetConnection()`），或者改用下面的 `MasterReplica` 路径。

如果 Sentinel 使用的 ACL 用户缺少 `+client|kill` 等权限，整个 `MULTI/EXEC` 会被 Redis 拒绝，旧主同样不会被降级，表现与网络隔离类似。

**情况二：配置了 `read-from`，走 `MasterReplica` 路径**

Lettuce 的 `SentinelTopologyRefresh` 已经和所有哨兵建立了 Pub/Sub 连接，收到 `+switch-master` 等事件后会：

1. 重新执行 `SENTINEL MASTER` / `SENTINEL REPLICAS`，刷新节点列表；
2. 更新 `MasterReplicaConnectionProvider` 中的主从节点；
3. `MasterReplicaChannelWriter` 把写命令路由到新的主节点，读命令按 `ReadFrom` 路由；
4. 旧连接被替换，客户端不需要重启。

写命令始终路由到主节点；`ReadFrom` 只影响只读命令。使用 `REPLICA_PREFERRED` 时，读请求可能命中从节点，存在异步复制带来的短暂不一致，是否开启要结合业务判断。

无论走哪条路径，都建议在应用层加一层重试：

- 对连接类异常、超时、`READONLY` 做有限次数、带退避的重试；
- 写操作尽量设计成幂等；
- 重试次数不要太多，避免故障转移期间放大流量；
- 为命令设置合理的 `timeout`，不要让业务线程长时间挂起。

#### 3.8 排查问题的常用命令

**确认哨兵视角的主节点**

```bash
redis-cli -p 26379 sentinel get-master-addr-by-name mymaster
redis-cli -p 26379 sentinel master mymaster
redis-cli -p 26379 sentinel replicas mymaster
```

**确认客户端连到了哪个节点**

```bash
docker compose exec redis-6391 \
  redis-cli --no-auth-warning -a 123456 client list

docker compose exec redis-6391 \
  redis-cli --no-auth-warning -a 123456 info replication
```

**打开 Lettuce 调试日志**

```yaml
logging:
  level:
    io.lettuce.core: DEBUG
    org.springframework.data.redis: DEBUG
```

启动时会看到类似日志：

```text
Connecting to Redis using Sentinels [127.0.0.1:26379, ...], MasterId mymaster
Resolved Master mymaster SocketAddress redis-master:6379 to /127.0.0.1:6379
```

**常见错误对照**

| 错误 | 常见原因 | 处理 |
| --- | --- | --- |
| `Cannot connect to a Redis Sentinel: [127.0.0.1:26379]` | 哨兵没启动、端口没映射、防火墙 | 先 `redis-cli -p 26379 ping` |
| `Cannot provide redisAddress using sentinel for masterId mymaster` | master 名字写错，或哨兵没有监控这个主节点 | 核对 `sentinel.master` 与 `sentinel monitor` |
| `NOAUTH Authentication required` | Redis 有密码但客户端没配 | 配置 `spring.data.redis.password` |
| `Unable to connect to Redis`，哨兵日志正常 | 宿主机无法解析 `redis-master` | 配置 `/etc/hosts`，或让应用进同一 Docker 网络 |
| `READONLY You can't write against a read only replica` | 连到了旧主节点或从节点 | 开启 `read-from` 走拓扑刷新，或对 `READONLY` 做重试 |
| `Cannot determine topology from ...` | `MasterReplica` 路径下哨兵没有返回可用节点 | 检查 `SENTINEL MASTER` / `SENTINEL REPLICAS` |
| 故障转移后一直报连接超时 | 客户端缓存了旧地址且没有触发重连 | 检查 `timeout`、重连配置和应用重试逻辑 |

#### 3.9 推荐配置与小结

生产环境可以先用这样一套配置：

```yml
spring:
  redis:
    database: 0
    # Redis 数据节点的密码
    password: 123456
    # 建立tcp连接的超时时间, lettuce默认是10秒
    connect-timeout: 3s
    # 同步模式的命令超时时间, lettuce默认是1分钟, 需要注意
    timeout: 5s

    sentinel:
      # 必须和 sentinel monitor 里的名字完全一致
      master: mymaster
      # 哨兵地址列表，不是 Redis 节点地址
      nodes:
        - 127.0.0.1:26379
        - 127.0.0.1:26380
        - 127.0.0.1:26381
      # 如果哨兵本身也配置了 requirepass，需要单独设置
      password: 123456

    lettuce:
      shutdown-timeout: 200ms
      # 读操作也从主节点读取, 可设置读从节点, 打开后会启用 Lettuce 的 MasterReplica 拓扑刷新
      # Spring Boot 3.5.x才支持通过application.yml进行配置
      # read-from: UPSTREAM
      pool:
        enabled: true
        max-active: 20
        max-idle: 10
        min-idle: 5
        # 获取连接的最大等待时间
        max-wait: 3000
        # 空闲对象回收线程的运行间隔, 不设置min-idle参数无效
        time-between-eviction-runs: 30s
```

再通过Java配置来设置`KeepAlive`以及`TcpUserTimeout`参数。若Spring Boot版本低于3.5，再使用Java配置设置`read-from`参数来开启Lettuce 的 MasterReplica 拓扑刷新以及哨兵事件监听。

- 哨兵至少 3 个，最好 5 个，部署在不同机器、不同机架，避免和主节点一起故障。
- `quorum` 设为「多数」，例如 3 个哨兵设 2，5 个哨兵设 3；`quorum` 不是越大越好，要保证部分节点故障后仍能达成。
- 哨兵和 Redis 都开启密码或 ACL；不要把哨兵端口直接暴露到公网。
- 配置read-from参数监控哨兵的 `+sdown`、`+odown`、`+switch-master` 事件，定期做故障演练。
- 应用侧配置多个哨兵地址、短超时、有限重试和幂等写；对延迟敏感的读可以考虑 `REPLICA_PREFERRED`，但接受复制延迟。
- Sentinel 适合单分片的高可用；数据量大、需要水平扩展时使用 Redis Cluster。两者解决的是不同问题。
- 挂载配置目录并保留配置改写能力；否则故障转移后的拓扑无法持久化，重启会回到旧配置。
- **长连接场景建议开启 TCP keepalive 与 `TCP_USER_TIMEOUT`**：前者探测空闲连接是否存活，后者限制未确认数据的等待时间；`TcpUserTimeoutOptions` 需要 Lettuce 6.2.7+（Boot 2.7.18 需手动升级），且仅在 epoll/io_uring 上生效。

### 总结

Sentinel 的核心价值不是让 Redis 不丢数据，而是在主节点故障时，让系统自动恢复可写，并把新地址告诉客户端。把复制延迟、分区期间的写入丢失和客户端重试这几件事想清楚，才算真正用好了哨兵。
