> redis 6.2

### 使用docker搭建redis cluster集群(3主3从)

**所有的操作都在根目录~/Developer/docker-compose/redis-cluster-6.2执行**

#### 创建配置文件

为了方便，写了个shell脚本，懒人必备

createConfig.sh

```bash
for port in $(seq 6381 6386); 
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
masterauth 123456
dir /data
logfile /logs/nodes-${port}.log
appendonly yes
cluster-enabled yes 
cluster-config-file nodes-${port}.conf
cluster-node-timeout 5000
cluster-announce-ip host.docker.internal
cluster-announce-port ${port}
cluster-announce-bus-port 1${port}
EOF
done

```

然后执行`sh createConfig.sh`即可。最终生成的文件如图所示

![image-20230629184400461](./imgs/image-20230629184400461.png)

配置说明

```tex
# 允许其他机器访问redis服务
bind 0.0.0.0
# 连接端口
port 6381
# 密码
requirepass 123456
# 从节点需要配置主节点的密码, 不然主从同步时从节点无法从主节点同步到数据
masterauth 123456
# 数据根目录, 如rdb快照、aof文件、cluster-config-file指定的文件都在该目录下
dir /data
# 日志文件, 默认输出到控制台
logfile /logs/nodes-6381.log
# 开启aof持久化
appendonly yes
# 开启cluster集群模式
cluster-enabled yes
# 集群配置信息文件名, 记录了每个节点的地址、角色(master/slave)、slot等信息, 由redis自己生成, 位于数据目录下
cluster-config-file nodes-6381.conf
# 集群节点连接超时时间，每个节点都会检查其它节点是否挂了
cluster-node-timeout 5000
# docker所在的宿主机ip
cluster-announce-ip 192.168.2.102
# docker所在的宿主机映射端口
cluster-announce-port 6381
# docker所在的宿主机总线映射端口
cluster-announce-bus-port 16381
```

**注:**

* daemonize不能设置为yes，否则容器将启动不了。

* masterauth, 如果master节点设置了密码，slave节点配置文件必须指定该属性的值为master配置的密码，不然无法主从同步。

* cluster-announce-ip、cluster-announce-port、cluster-announce-bus-port作用，如果不设置这几个字段，cluster-config-file指定的集群配置信息文件将会记录的是容器的ip，如果各个节点不在同一台宿主机中，**那么各集群节点将无法通信**。当然如果在同一宿主机且同一网络下部署集群，那么容器之间是可以通过ip访问的，也就是说集群节点可以相互通信，**redis集群是可以正常工作的**。但是这样会出现一个新问题，客户端连接redis集群时，**返回的拓扑结构也是cluster-config-file配置文件里的ip，即容器ip(即便客户端指定的节点信息是宿主机ip也没用)。**也就是说客户端若无法直接访问集群的容器ip，**则不能连接redis集群**。

  测试现象：

  客户端配置

  ```yml
  spring:
    data:
      redis:
        cluster:
          # 使用宿主机ip
          nodes: 127.0.0.1:6381,127.0.0.1:6382,127.0.0.1:6383,127.0.0.1:6384,127.0.0.1:6385,127.0.0.1:6386
        password: 123456
        connect-timeout: 5000
        timeout: 30000
  ```

  集群部署信息

  部署在同一宿主机同一网络下，且未设置cluster-announce-ip、cluster-announce-port、cluster-announce-bus-port相关字段

  集群节点：172.19.0.101:6381 172.19.0.102:6382 172.19.0.103:6383 172.19.0.104:6384 172.19.0.105:6385 172.19.0.106:6386

  **每个redis节点都会绑定端口到宿主机的对应端口上**

  由于macos docker中，宿主机是不能访问容器的，将会报以下错误。

  ```txt
  connection timed out after 5000 ms: /172.19.0.102:6382
  connection timed out after 5000 ms: /172.19.0.103:6383
  connection timed out after 5000 ms: /172.19.0.101:6381
  connection timed out after 5000 ms: /172.19.0.105:6385
  connection timed out after 5000 ms: /172.19.0.106:6386
  connection timed out after 5000 ms: /172.19.0.104:6384
  ```

  由此可见，客户端连接时会使用cluster-config-file配置文件里的ip、port。

* 集群节点之间是通过另外一个名为总线端口(bus-port)来通信，该端口为port+10000，因此为16381，宿主机映射端口时将宿主机的16381端口与容器的16381端口进行映射，所以cluster-announce-bus-port得值设置16381。这样各集群节点就可以通过宿主机ip+映射端口进行通信了。

* **集群节点之间使用cluster-announce-ip:cluster-announce-bus-port通信，客户端连接集群使用cluster-announce-ip:cluster-announce-port通信。因此我们可以设置cluster-announce-ip的值为host.docker.internal，这样集群节点之间可以借助宿主机来通信，而客户端宿主机则可以配置host.docker.internal指向127.0.0.1，客户端也能连上集群了，这样子可以不用依赖宿主机具体的ip信息了，即便没有网络也能愉快的玩耍。**

* cluster-config-file内容示例

  拿第一行来说明

  ce30a10f22dfea5374588a5a34217d4053dea863：节点唯一标识。

  192.168.2.102:6381@16381：节点ip、port、bus-port，也就是**cluster-announce-ip、cluster-announce-port、cluster-announce-bus-port**配置的值。

  master: 该节点为master。

  0-5460: 该节点分配的hash slot，总共16384个。

  第二行的节点是slave节点，4d8bdde1b80182d3da1c8ac751ce495470a82d14代表master节点标识，然后没有hash slot信息。

  ```tex
  ce30a10f22dfea5374588a5a34217d4053dea863 192.168.2.102:6381@16381 master - 0 1687967066000 1 connected 0-5460
  c71b8b1d7ed8048a1c0794fa9eff89f02c527c30 192.168.2.102:6386@16386 slave 4d8bdde1b80182d3da1c8ac751ce495470a82d14 0 1687967067151 2 connected
  47b577cbb59fae528f10d7928755b41528097d1b 192.168.2.102:6385@16385 slave ce30a10f22dfea5374588a5a34217d4053dea863 0 1687967066147 1 connected
  5d17c4f2a3e2715b868e32b05d7c997fadaa2233 192.168.2.102:6384@16384 slave b6fa28612b4fb1f18cb9a3aec86d0363a4f01713 0 1687967065340 3 connected
  4d8bdde1b80182d3da1c8ac751ce495470a82d14 192.168.2.102:6382@16382 myself,master - 0 1687967065000 2 connected 5461-10922
  b6fa28612b4fb1f18cb9a3aec86d0363a4f01713 192.168.2.102:6383@16383 master - 0 1687967067000 3 connected 10923-16383
  vars currentEpoch 6 lastVoteEpoch 0
  ```

  

#### 编写docker-compose.yml文件

编写docker-compose文件来一键启动6个redis节点

```yaml
services:
  redis-6381:
    image: redis:6.2
    container_name: redis-6381
    ports:
      - 6381:6381
      - 16381:16381
    volumes:
      - ./6381/conf/redis.conf:/etc/redis.conf
      - ./6381/data:/data
      - ./6381/logs:/logs
    command: ["redis-server", "/etc/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-cluster:
        aliases:
          - redis-6381
        ipv4_address: 172.19.0.101
          
  redis-6382:
    image: redis:6.2
    container_name: redis-6382
    ports:
      - 6382:6382
      - 16382:16382
    volumes:
      - ./6382/conf/redis.conf:/etc/redis.conf
      - ./6382/data:/data
      - ./6382/logs:/logs
    command: ["redis-server", "/etc/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-cluster:
        aliases:
          - redis-6382
        ipv4_address: 172.19.0.102
          
  redis-6383:
    image: redis:6.2
    container_name: redis-6383
    ports:
      - 6383:6383
      - 16383:16383
    volumes:
      - ./6383/conf/redis.conf:/etc/redis.conf
      - ./6383/data:/data
      - ./6383/logs:/logs
    command: ["redis-server", "/etc/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-cluster:
        aliases:
          - redis-6383
        ipv4_address: 172.19.0.103
          
  redis-6384:
    image: redis:6.2
    container_name: redis-6384
    ports:
      - 6384:6384
      - 16384:16384
    volumes:
      - ./6384/conf/redis.conf:/etc/redis.conf
      - ./6384/data:/data
      - ./6384/logs:/logs
    command: ["redis-server", "/etc/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-cluster:
        aliases:
          - redis-6384
        ipv4_address: 172.19.0.104
          
  redis-6385:
    image: redis:6.2
    container_name: redis-6385
    ports:
      - 6385:6385
      - 16385:16385
    volumes:
      - ./6385/conf/redis.conf:/etc/redis.conf
      - ./6385/data:/data
      - ./6385/logs:/logs
    command: ["redis-server", "/etc/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-cluster:
        aliases:
          - redis-6385
        ipv4_address: 172.19.0.105
          
  redis-6386:
    image: redis:6.2
    container_name: redis-6386
    ports:
      - 6386:6386
      - 16386:16386
    volumes:
      - ./6386/conf/redis.conf:/etc/redis.conf
      - ./6386/data:/data
      - ./6386/logs:/logs
    command: ["redis-server", "/etc/redis.conf"]
    environment:
      - TZ=Asia/Shanghai
    networks:
      redis-cluster:
        aliases:
          - redis-6386
        ipv4_address: 172.19.0.106

networks:
  redis-cluster:
    name: redis-cluster
    driver: bridge
    ipam:
      config:
        - subnet: 172.19.0.0/16
          gateway: 172.19.0.1
```

启动节点

```bash
# 启动
docker compose run -d
# 查看容器
docker compose ps
```

#### 将各节点加入到集群中

上面还只是启动了6个redis节点，没有加入到共同的集群中。

随意进入一个容器中

```bash
docker compose exec -it redis-6381 /bin/bash
```

使用下面命令创建集群

```bash
redis-cli -a 123456 --cluster create 172.19.0.101:6381 172.19.0.102:6382 172.19.0.103:6383 172.19.0.104:6384 172.19.0.105:6385 172.19.0.106:6386 --cluster-replicas 1
```

其中`--cluster-replicas 1`表示每个master只有1个slave节点。

#### 查看集群信息

连接任意个节点`redis-cli -p 6381`，执行以下命令可查看集群信息

```bash
cluster info
```

结果

```tex
# 集群状态
cluster_state:ok
# 总的hash slot数量
cluster_slots_assigned:16384
# 正常的hash slot数量
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
# 总共节点数
cluster_known_nodes:6
# 分片大小，因为只有3个master，所以为3
cluster_size:3
cluster_current_epoch:6
cluster_my_epoch:1
cluster_stats_messages_ping_sent:1237
cluster_stats_messages_pong_sent:1285
cluster_stats_messages_sent:2522
cluster_stats_messages_ping_received:1280
cluster_stats_messages_pong_received:1237
cluster_stats_messages_meet_received:5
cluster_stats_messages_received:2522
```
查看节点信息

```bash
cluster nodes
```

结果和cluster-config-file指定的文件内容一样

```tex
3369a4635ddca9c23247927b80f52b53cf6e98df 192.168.2.102:6386@16386 slave febb65499a03fb25184a6a1fc90b46e295ff4d97 0 1688036065000 3 connected
4f20c39196e0655ef3ce4ef51ed20489cba3e5f0 192.168.2.102:6381@16381 myself,master - 0 1688036066000 1 connected 0-5460
febb65499a03fb25184a6a1fc90b46e295ff4d97 192.168.2.102:6383@16383 master - 0 1688036066485 3 connected 10923-16383
e13bc519b106c9a50df89091a28fc4663af4c579 192.168.2.102:6382@16382 master - 0 1688036066588 2 connected 5461-10922
128564cd3bab4205b6db0a67871d003f87c744a3 192.168.2.102:6384@16384 slave 4f20c39196e0655ef3ce4ef51ed20489cba3e5f0 0 1688036065487 1 connected
8d838e07718f8181d73993f0d0509632ce6f95cb 192.168.2.102:6385@16385 slave e13bc519b106c9a50df89091a28fc4663af4c579 0 1688036065000 2 connected
vars currentEpoch 6 lastVoteEpoch 0

```

查看hash slot分布情况

```bash
cluster slots
```

结果

代表0-5460属于192.168.2.102:6381节点，192.168.2.102:6384是192.168.2.102:6381从节点

5461-10922属于192.168.2.102:6382节点，192.168.2.102:6385是192.168.2.102:6382从节点

10923-16383属于192.168.2.102:6383节点，192.168.2.102:6386是192.168.2.102:6383从节点

```tex
1) 1) (integer) 0
   2) (integer) 5460
   3) 1) "192.168.2.102"
      2) (integer) 6381
      3) "4f20c39196e0655ef3ce4ef51ed20489cba3e5f0"
   4) 1) "192.168.2.102"
      2) (integer) 6384
      3) "128564cd3bab4205b6db0a67871d003f87c744a3"
2) 1) (integer) 5461
   2) (integer) 10922
   3) 1) "192.168.2.102"
      2) (integer) 6382
      3) "e13bc519b106c9a50df89091a28fc4663af4c579"
   4) 1) "192.168.2.102"
      2) (integer) 6385
      3) "8d838e07718f8181d73993f0d0509632ce6f95cb"
3) 1) (integer) 10923
   2) (integer) 16383
   3) 1) "192.168.2.102"
      2) (integer) 6383
      3) "febb65499a03fb25184a6a1fc90b46e295ff4d97"
   4) 1) "192.168.2.102"
      2) (integer) 6386
      3) "3369a4635ddca9c23247927b80f52b53cf6e98df"
```

### 验证

#### 验证主从是否同步

接下来，往redis中添加数据

还是任意连接一个master节点，因为slave节点不允许新增数据。

进入容器内部

```bash
docker compose exec -it redis-6381 /bin/bash
```

连接redis

```bash
redis-cli -p 6381
auth 123456
```

新增数据

```bash
set username wastonl
```

结果

```tex
(error) MOVED 14315 192.168.2.102:6383
```

表明redis经过hash计算，`username`这个key需要存放到192.168.2.102:6383节点中，因此连接到192.168.2.102:6383节点再进行该操作。

```bash
redis-cli -p 6383
auth 123456
set username wastonl
```

结果就ok了。

然后再去192.168.2.102:6383节点的从节点去查询数据，看看数据数据是否被正确同步到从节点中，可以通过`cluster nodes`查看从节点192.168.2.102:6386。

```bash
get username
```

结果

```tex
(error) MOVED 14315 192.168.2.102:6383
```

**Redis Cluster集群中的从节点，官方默认设置的是不分担读请求的、只作备份和故障转移用,当有请求读向从节点时，会被重定向到对应的主节点来处理。**

需要使用readonly命令才能读取数据，断开连接后，该命令会失效，需要重新使用readonly才能读取数据。

```bash
readonly
get username
```

结果

```tex
"wastonl"
```

#### 验证是否故障转移

如果master挂了，slave节点会被选举成新的master来工作，掌管原来master分配的hash slot。

停掉6381节点(master)

```bash
docker compose stop redis-6381
```

连接6382节点查询集群信息

```bash
cluster info
```

结果

```tex
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
cluster_current_epoch:7
cluster_my_epoch:2
cluster_stats_messages_ping_sent:1776
cluster_stats_messages_pong_sent:1832
cluster_stats_messages_meet_sent:1
cluster_stats_messages_fail_sent:4
cluster_stats_messages_auth-ack_sent:1
cluster_stats_messages_sent:3614
cluster_stats_messages_ping_received:1832
cluster_stats_messages_pong_received:1777
cluster_stats_messages_fail_received:1
cluster_stats_messages_auth-req_received:1
cluster_stats_messages_received:3611
```

可以看到集群状态还是正常的

```bash
cluster nodes
```

结果

```tcl
28564cd3bab4205b6db0a67871d003f87c744a3 192.168.2.102:6384@16384 master - 0 1688037075078 7 connected 0-5460
8d838e07718f8181d73993f0d0509632ce6f95cb 192.168.2.102:6385@16385 slave e13bc519b106c9a50df89091a28fc4663af4c579 0 1688037073640 2 connected
3369a4635ddca9c23247927b80f52b53cf6e98df 192.168.2.102:6386@16386 slave febb65499a03fb25184a6a1fc90b46e295ff4d97 0 1688037073000 3 connected
e13bc519b106c9a50df89091a28fc4663af4c579 192.168.2.102:6382@16382 myself,master - 0 1688037073000 2 connected 5461-10922
febb65499a03fb25184a6a1fc90b46e295ff4d97 192.168.2.102:6383@16383 master - 0 1688037074666 3 connected 10923-16383
4f20c39196e0655ef3ce4ef51ed20489cba3e5f0 192.168.2.102:6381@16381 master,fail - 1688036983438 1688036982426 1 disconnected
```

可以看到6381节点的状态是fail，而6381节点的从节点6384变成了新的主节点，并且hash slot还是0-5460。

**如果重新启动6381节点，会看到6381节点变成了6384节点的从节点了。**

### 集群模式下客户端发送命令到 Redis 服务端的全过程

Redis Cluster 没有像 Codis、Twemproxy 那样的代理层，命令的路由是由客户端完成的。客户端本地维护一份 `slot -> 节点` 的映射，命令直接发送到负责该槽位的节点；节点只负责校验和返回重定向，不会替客户端转发命令。

以 Spring Boot 默认的 Lettuce 为例，一次命令的完整链路如下：

```text
业务代码
  └─ RedisTemplate.opsForValue().set(...)
       └─ LettuceClusterConnection
            └─ StatefulRedisClusterConnection（共享的集群连接）
                 └─ ClusterDistributionChannelWriter
                      ├─ 取命令的第一个 key，计算 CRC16(key) % 16384
                      ├─ 从 Partitions 中查到该槽位对应的 master 节点
                      └─ 通过该节点的 Netty Channel 发送 RESP 命令
                           └─ Redis 节点校验槽位、执行命令
                                └─ 正常响应 / -MOVED / -ASK
```

下面按阶段拆开说明。

#### 1. 建立连接与拓扑发现

`spring.data.redis.cluster.nodes` 配置的节点只是“种子节点”，客户端并不要求把集群所有节点都配全。连接建立后，客户端会向种子节点发送拓扑查询命令：

* Lettuce 使用 `CLUSTER NODES`（部分客户端使用 `CLUSTER SLOTS`，Redis 7 还提供了 `CLUSTER SHARDS`），拿到每个节点的 id、地址、角色（master/replica）、负责的槽位、epoch 等信息；
* 解析后生成客户端的槽位映射表（Lettuce 中对应 `Partitions`），并缓存起来；
* 之后每条命令都基于这份映射直接路由，不需要每次都查询集群。

Lettuce 的实现里，拓扑在第一次真正使用连接时加载（`RedisClusterClient#getPartitions()`），随后由拓扑刷新任务维护。连接本身按节点按需创建，并缓存在 `PooledClusterConnectionProvider` 中；Lettuce 的连接是多路复用的，一条物理连接可以同时处理多个线程的请求。

#### 2. 计算槽位并选择节点

Redis Cluster 固定有 16384 个槽位，key 与槽位的映射关系是：

```text
slot = CRC16(key) mod 16384
```

在进入 Lettuce 之前，`RedisTemplate` 会先用 `KeySerializer`/`ValueSerializer` 把 key 和 value 序列化成 `byte[]`，所以 CRC16 计算的是**序列化之后**的 key 字节。使用不同的序列化器，同一个字符串 key 也可能落到不同的槽位（带类型信息或前缀的序列化器尤其明显）。

客户端拿到命令后，会取命令携带的第一个 key 计算槽位（Lettuce 的 `ClusterDistributionChannelWriter` 中通过 `args.getFirstEncodedKey()` 取得），再从 `Partitions` 中找到负责该槽位的 master 节点，最后从连接缓存中取出到该节点的连接发送命令（`PooledClusterConnectionProvider#getConnectionAsync(intent, slot)`）。

例如前面验证主从同步时的 `set username wastonl`：

```text
CRC16("username") % 16384 = 14315
14315 属于 10923-16383，由 192.168.2.102:6383 负责
```

所以即使客户端连的是 6381，命令最终也会被发送到 6383。

**hash tag**

如果多个 key 需要落在同一个槽位（事务、Lua 脚本、`MGET`/`MSET` 等），可以用 `{}` 指定参与哈希的部分，只有第一对 `{}` 中的内容会参与 CRC16 计算：

```text
user:{1001}:name
user:{1001}:age
order:{1001}:20231201
```

这三个 key 都按 `1001` 计算槽位，因此位于同一个节点。注意 `{}` 中不能为空，`user:{}:name` 会按整个 key 计算。

**没有 key 或多key的命令**

像 `PING`、`INFO`、`CLUSTER INFO` 这类命令不携带 key，Lettuce 会把它们发送到默认连接（通常是种子节点之一）。而 `MGET`、`MSET`、`DEL` 这类多 key 命令，Lettuce 会先按槽位对 key 分组，再分别发送到对应节点并合并结果（`RedisAdvancedClusterAsyncCommandsImpl` 中通过 `SlotHash.partition` 完成）；如果 key 跨槽位且命令要求原子性，服务端会返回 `CROSSSLOT` 错误。

#### 3. 服务端如何处理命令

节点收到命令后，大致经过以下步骤：

1. 网络层读取并解析 RESP 协议数据；
2. `processCommand` 做命令查找、参数个数、认证/ACL、内存、持久化等检查；
3. 集群模式下，执行前会调用 `getNodeByQuery` 计算命令中所有 key 的槽位，并判断当前节点是否有权处理：
   * 槽位由当前节点负责：继续执行；
   * 槽位不由当前节点负责：返回 `-MOVED slot host:port`，告诉客户端去正确的节点；
   * 槽位正在迁移：根据 key 是否还在当前节点，返回 `-ASK` 或本地处理；
   * 多个 key 落在不同槽位：返回 `-CROSSSLOT`；
4. 校验通过后执行命令，读写内存中的字典，处理过期时间，并把写操作传播给从节点和 AOF；
5. 把结果按 RESP 协议写回客户端。

这里有两个关键点：

* **节点不会替客户端转发命令。** `MOVED`/`ASK` 只是“指路”，真正的重发由客户端完成；
* **命令执行仍然是单线程的。** Redis 6 的 I/O 多线程只负责网络读写，命令执行依然在主线程串行进行，因此单个节点的吞吐受限于这个模型。

集群节点之间的故障检测、槽位迁移、选主等，则是通过 `cluster-announce-bus-port`（客户端端口 + 10000）组成的总线通道，用 Gossip 协议完成的。客户端只连接普通端口，不参与总线通信。

#### 4. MOVED 与 ASK：两种重定向

| 响应 | 含义 | 客户端动作 | 是否更新本地拓扑 |
| --- | --- | --- | --- |
| `-MOVED slot host:port` | 槽位已经永久归属另一个节点（主从切换、槽位迁移完成、扩容等） | 向新节点重发命令 | 是（触发拓扑刷新） |
| `-ASK slot host:port` | 槽位正在迁移，key 暂时不在源节点 | 先向目标节点发送 `ASKING`，再发送原命令，只对本次请求生效 | 否 |

`MOVED` 是比较常见的：前面停掉 6381 后，6384 被选举为新的 master，客户端原来记录的 `0-5460 -> 6381` 就过期了，再访问这些槽位时会收到 `MOVED`，直到客户端刷新拓扑。

`ASK` 出现在槽位迁移过程中：源节点上已经找不到这个 key，但槽位还没有正式移交给目标节点。客户端需要先发 `ASKING`，目标节点才会临时处理这个 key；这个重定向只对当前命令有效，不能更新槽位映射。

Lettuce 对这两种重定向的处理在 `ClusterCommand#complete()` 和 `ClusterDistributionChannelWriter#doWrite()` 中：

* 发现响应是 `MOVED`/`ASK` 后，解析出目标地址；
* 从连接缓存中拿到目标节点的连接，重新发送命令；
* 如果是 `ASK`，会在原命令前插入一条 `ASKING`；
* 重定向次数受 `max-redirects` 限制（Lettuce 默认 5 次），超过后把重定向错误返回给调用方，避免无限重试；
* 同时通过 `ClusterEventListener` 通知拓扑刷新器，触发自适应刷新（见下一节）。

#### 5. 响应返回客户端

目标节点执行完命令后，通过同一条 TCP 连接把 RESP 响应写回。Lettuce 的 Netty 解码器解析响应，完成对应的 `RedisFuture`；同步 API 会等待结果，最终由 `RedisTemplate` 按配置的序列化器把字节反序列化成 Java 对象返回给业务代码。

整个过程中连接是复用的：一条到节点的连接可以承载多个并发请求，Lettuce 依靠请求/响应中的顺序和异步机制进行匹配，不会为每个请求新建连接。

#### 6. 完整示例

以 `redis-cli -c -p 6381` 执行 `set username wastonl` 为例：

1. 客户端从 6381 获取拓扑，得知 14315 号槽由 6383 负责；
2. 客户端直接向 6383 发送 `SET username wastonl`；
3. 6383 校验槽位由自己负责，执行写入，并同步给从节点 6386；
4. 6383 返回 `OK`，客户端把结果返回给调用方。

如果客户端本地拓扑还是旧的（比如 14315 仍指向 6381）：

1. 6381 收到命令后发现槽位不归自己管，返回 `-MOVED 14315 192.168.2.102:6383`；
2. 客户端根据重定向把命令重发到 6383；
3. 同时（开启自适应刷新时）后台刷新拓扑，后续请求不再走弯路。

`redis-cli` 不加 `-c` 时不会自动跟随重定向，所以会直接看到 `(error) MOVED ...`；加上 `-c` 后由 redis-cli 内部完成重发。

#### 7. 几个容易踩坑的点

* **多 key 操作尽量使用 hash tag**，否则可能遇到 `CROSSSLOT`；
* **默认读请求也发往 master**。从节点默认不处理读请求，直接读会收到 `MOVED`；需要读从节点时，`redis-cli` 要先执行 `readonly`，客户端则要配置 `ReadFrom`；
* **集群模式只支持 db0**，`SELECT` 命令不可用；
* **客户端拓扑不是实时的**，故障转移、扩容、迁移后需要依靠重定向和拓扑刷新来收敛，这也是下一节要重点配置的内容。

### Spring Boot Lettuce 客户端集群配置

Spring Boot 3.x 使用 `spring.data.redis.*` 前缀（2.x 是 `spring.redis.*`），默认客户端是 Lettuce。下面以 3.x 为例。

#### 1. 引入依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

<!-- Lettuce 连接池依赖，使用连接池时必须引入 -->
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-pool2</artifactId>
</dependency>
```

`spring-boot-starter-data-redis` 默认引入 `lettuce-core`；如果同时引入了 Jedis，需要通过 `spring.data.redis.client-type` 显式指定。

#### 2. 基础集群配置

```yaml
spring:
  data:
    redis:
      client-type: lettuce
      password: 123456
      # 建立tcp连接的超时时间, lettuce默认是10秒
      connect-timeout: 3s
      # 同步模式的命令超时时间, lettuce默认是1分钟, 需要注意
      timeout: 5s
      cluster:
        # 种子节点，至少配置一个，不需要写全
        nodes:
          - host.docker.internal:6381
          - host.docker.internal:6382
          - host.docker.internal:6383
        # 跟随 MOVED/ASK 的最大重定向次数，默认值5
        max-redirects: 5
      lettuce:
        shutdown-timeout: 100ms
```

说明：

* `cluster.nodes` 只是初始种子节点，客户端会通过 `CLUSTER NODES` 发现完整拓扑；
* 示例中的 `host.docker.internal` 与前面 `cluster-announce-ip` 的配置对应，客户端从拓扑里拿到的也是这个地址；实际部署时替换成客户端能够访问的节点地址；
* `max-redirects` 对应 Lettuce 的 `ClusterClientOptions.maxRedirects`，不配置时 Lettuce 默认为 5；
* `connect-timeout` 是建立 TCP 连接的超时时间，`timeout` 是命令执行的超时时间，两者不要混淆；
* `password` 会应用到所有节点；如果各节点密码不同，需要自己定义 `RedisClusterConfiguration` 或 `RedisConnectionFactory`。

#### 3. 连接池配置

```yaml
spring:
  data:
    redis:
      lettuce:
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

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | classpath 存在 `commons-pool2` 时自动开启 | 关闭可设为 `false` |
| `max-active` | 8 | 池中最多可分配的对象数，负数表示不限制 |
| `max-idle` | 8 | 最大空闲对象数，负数表示不限制 |
| `min-idle` | 0 | 最小空闲对象数，只有 `time-between-eviction-runs` 为正数时才生效 |
| `max-wait` | -1（无限等待） | 池耗尽时获取连接的最大等待时间，建议设置正数快速失败 |
| `time-between-eviction-runs` | 未设置 | 空闲对象回收线程的运行间隔，设置后才会启用回收 |

参数本身的含义是清晰的，真正容易误判的是三件事：**池里装的是什么**、**普通命令到底走不走池**、**"阻塞命令"是谁识别出来的**。下面逐个拆开。

##### 3.1 池里装的是什么

* 非集群模式下，池对象是 `StatefulRedisConnection`，一条到单个 Redis 的物理连接；
* 集群模式下，池对象是 `StatefulRedisClusterConnection`，它不是"一条连接"，而是一整套：Lettuce 会按需为集群中访问到的每个节点各建一条物理连接（读、写 intent 分开维护）。所以一个池对象往往对应 N 条物理连接，`max-active: 8` 在 3 主 3 从的集群上会被放大成"最多 8 × 节点数"，再乘以应用实例数；
* 池也不是只有一个。Spring Data Redis 按**连接类型**分别建池（`LettucePoolingConnectionProvider` 内部是 `Map<Class<?>, GenericObjectPool>`），每个池都套用同一份 `poolConfig`：

| 池的 key（连接类型） | 谁在用 | 与普通命令是否共用 |
| --- | --- | --- |
| `StatefulConnection` | 共享连接（默认）+ 阻塞命令/事务/pipeline 的专用连接 | 共用同一个池 |
| `StatefulRedisPubSubConnection` | `subscribe` / `MessageListener` 订阅 | 独立池 |
| `StatefulRedisClusterConnection` | 集群级命令（`ClusterCommandExecutor`，如跨节点 `keys()`、`flushDb()`） | 独立池 |

也就是说，`max-active` 是"每种连接类型各自的上限"，不是整个客户端的全局总上限。

##### 3.2 普通命令会不会从池里拿连接

默认不会——准确地说，只在第一次拿一次。

`LettuceConnectionFactory` 的 `shareNativeConnection` 默认为 `true`，Spring Boot 没有暴露对应属性。为 `true` 时的行为是：

1. 第一次真正访问 Redis 时，从池里借一条 `StatefulConnection` 作为共享原生连接并缓存（懒加载，`eagerInitialization` 默认 `false`）；
2. 之后所有普通命令都复用它，**用完不归还，一直占用到 `LettuceConnectionFactory` 销毁**；
3. 每次命令拿到的 `LettuceConnection` 只是轻量的壳，内部的 sync/async 视图都指向同一条共享连接。

```text
shareNativeConnection=true（默认）

首次 GET：
  RedisTemplate
    └─ LettuceConnectionFactory#getConnection()
         └─ SharedConnection#getConnection()
              └─ connectionProvider.getConnection(StatefulConnection.class)
                   └─ pool.borrowObject()      ← 只有这一次经过连接池
                        └─ 缓存为 shared connection

之后的 GET/SET：
  RedisTemplate → LettuceConnection → shared connection → 目标节点
```

因为这条共享连接长期被占用，它不会被算作"空闲对象"，`max-idle`、`min-idle` 对它都不起作用，池里实际可用的名额也永远少一个。

如果确实需要每条命令都从池里借，只能关掉共享连接（Boot 没有对应属性，需要改 Bean）：

```java
@Bean
static BeanPostProcessor shareNativeConnectionDisabler() {
    return new BeanPostProcessor() {
        @Override
        public Object postProcessAfterInitialization(Object bean, String beanName) {
            if (bean instanceof LettuceConnectionFactory factory) {
                // 关闭共享原生连接，普通命令也会走连接池
                factory.setShareNativeConnection(false);
                // 共享连接默认不校验，关掉共享后顺便打开校验
                factory.setValidateConnection(true);
            }
            return bean;
        }
    };
}
```

代价是每次操作都要借一次、还一次（一次 `RedisTemplate` 调用对应一个 `LettuceConnection`，它内部的多条命令会复用同一次借到的连接；集群模式下每次借到的仍是一整套覆盖所有节点的集群连接），池竞争与连接创建开销都会上升。除非应用里阻塞命令非常多，或者需要每条命令独立的连接状态（`SELECT` 切库、`CLIENT SETNAME` 之类），一般不建议关。

##### 3.3 哪些操作才会真正经过连接池

| 操作 | 使用哪条连接 | 是否经过连接池 |
| --- | --- | --- |
| `get`/`set`/`hset`/`incr` 等普通命令 | 共享连接 | 否（首次借出一条后长期占用） |
| `opsForList().leftPop(key, timeout, unit)`（BLPOP）、`rightPop(key, timeout, unit)`（BRPOP）、`rightPopAndLeftPush(key, destKey, timeout, unit)`（BRPOPLPUSH） | 专用连接 | 是，每个调用借一条，`close()` 时归还 |
| `opsForZSet().popMin(key, timeout, unit)`（BZPOPMIN）、阻塞版 `popMax` | 专用连接 | 是 |
| 带 `block(...)` 的 `opsForStream().read(...)`、`xReadGroup` | 专用连接 | 是 |
| `SessionCallback` 中的事务（`MULTI`/`EXEC`）、`connection.watch(...)` | 专用连接 | 是 |
| `RedisTemplate.executePipelined(...)` | 专用连接 | 是 |
| `convertAndSend`（`PUBLISH`） | 共享连接 | 否 |
| `MessageListener` 订阅（`SUBSCRIBE`/`PSUBSCRIBE`） | 专用连接（pub/sub 独立池） | 是 |
| 跨节点集群命令（`keys()`、`flushDb()`） | `ClusterCommandExecutor` 的连接（独立池） | 是 |
| `connection.execute("BLPOP", ...)` 这类原生命令 | 共享连接 | 否 |

结论很直接：只做普通 `GET`/`SET` 的应用，连接池基本是"闲置"的，`max-active` 调大没有任何收益；池相关参数只对表中后几类操作有意义。

##### 3.4 "阻塞命令"不是 Spring Boot 识别的

Spring Boot 在这条链路上只负责装配：

* 读 `spring.data.redis.lettuce.pool.*`，由 `isPoolEnabled()` 判断开关（显式 `enabled`，否则看 classpath 上有没有 `commons-pool2`），生成 `LettucePoolingClientConfiguration` 交给 `LettuceConnectionFactory`；
* 它不知道命令是什么，也不判断命令是否阻塞。

真正的区分写死在 Spring Data Redis 的实现里：

* `LettuceConnection#getAsyncConnection()` 决定默认走哪条连接：`isQueueing()`（`MULTI` 事务）或 `isPipelined()`（pipeline）为 `true` 时返回专用连接，否则返回共享连接；
* 阻塞语义的方法在自己的实现里显式借用专用连接，例如 `LettuceListCommands#bLPop` 调用的是 `connection.invoke(connection.getAsyncDedicatedConnection())`，`bRPop`、`bRPopLPush`、`bZPopMin` 以及设置了 `block(...)` 的 `xRead`/`xReadGroup` 都是同样的写法；
* 订阅走 `LettuceConnectionProvider.getConnection(StatefulRedisPubSubConnection.class)`，发布走普通路径。

所以判定依据是**你调用的方法**，而不是命令名。绕过 API 直接发原生命令时，就没有这层识别了：

```java
// 仍然走共享连接，不会借用专用连接
redisTemplate.execute((RedisCallback<Object>) connection ->
        connection.execute("BLPOP", "my-list".getBytes(), "30".getBytes()));
```

这种行为放在共享连接上是有代价的：Redis 对单条连接是按顺序处理的，`BLPOP` 阻塞期间，该连接上后续所有命令的响应都要排在它后面，普通命令会被一起拖住；同时 `spring.data.redis.timeout`（命令超时）也会作用在它上面，阻塞时长超过命令超时就变成 `RedisCommandTimeoutException`。需要等待的阻塞命令，请使用 `ListOperations`/`ZSetOperations`/`StreamOperations` 提供的阻塞方法，让 Spring Data Redis 帮你换到专用连接上。

##### 3.5 阻塞命令为什么必须用独立连接

* 原因就是上一条：一条连接上的命令是串行的，阻塞命令没返回之前，这条连接不能给别人用；共享连接一旦被阻塞，整个应用的 Redis 调用都会排队；
* 专用连接在 `LettuceConnection#close()` 时归还（`LettucePoolingConnectionProvider#release` → `pool.returnObject`），归还前如果还挂着未结束的 `MULTI`，会先 `discard`；
* 每个并发阻塞调用独占一条连接，所以 `max-active` 至少要覆盖"同时进行的阻塞操作数"。超出时，多出来的线程会在 `max-wait` 内等池，等不到就抛 `PoolException`（最终表现为 `RedisConnectionFailureException`）；
* 也正因为"每次调用借一条"，阻塞命令的并发度、连接数、池容量三者是直接挂钩的，和普通命令的 QPS 无关。

##### 3.6 参数怎么配对

* **`max-wait` 建议设置正数**：默认 `-1` 表示无限等待，池耗尽时请求会一直卡在 `borrowObject()` 上，投递线程也会被拖死；几百毫秒到几秒即可，让问题尽早暴露。
* **`max-active` 不要设成 1**：共享连接已经占掉一个名额，剩下名额为 0 时，任何阻塞命令/事务都会永久等待（配合 `max-wait=-1`）。
* **`max-active` 按"并发阻塞操作数"估**，不是按 QPS。Lettuce 普通命令靠多路复用，QPS 再高也不需要更多连接。
* **`min-idle` 必须搭配正的 `time-between-eviction-runs`**：没有空闲回收线程，`min-idle` 不会补齐，空闲连接也不会被淘汰。
* **`max-idle` 不要大于 `max-active`**，否则多余的空闲对象永远不会被保留，配置没有意义。
* **集群模式下别按 Jedis 的直觉调大**：池中一个对象就是一整套到各节点的连接，`max-active: 8` 在 3 节点集群上已经是十几到二十几条物理连接，再乘实例数。普通命令场景甚至可以 `enabled: false`，直接减少连接数。
* **`shareNativeConnection` 保持默认 `true`**，只有明确需要"每次操作独立连接"时才关闭；关闭后池的容量需求会明显上升（每次操作都占一次名额，且每次操作结束才归还）。
* 需要连接可用性校验时可以 `factory.setValidateConnection(true)`：共享连接默认不校验，网络抖动后可能第一条命令才失败。

##### 3.7 怎么验证池有没有生效

* 看连接数就能分辨：

```bash
# 并发执行大量普通命令，单个节点上的客户端连接数基本不变（共享连接）
docker compose exec redis-6381 redis-cli -a 123456 client list | wc -l

# 同时发起 10 个阻塞调用（如 leftPop(key, 30, SECONDS)），会立刻多出 10 条专用连接
```

* 把 `max-active` 临时改成 2，再并发 10 个阻塞调用：普通命令依旧正常，阻塞调用会陆续抛 `PoolException`/`RedisConnectionFailureException` —— 这正好证明池只作用于阻塞/事务等专用连接路径。
* 池本身的日志很少（只在归还异常、销毁时发现"未归还连接"才 WARN），所以日常排查还是以连接数、`PoolException` 和 `max-wait` 超时为主。

#### 4. 拓扑刷新机制

集群的拓扑会变化：主从切换、槽位迁移、节点扩缩容、网络分区恢复等。客户端的槽位映射一旦过期，就会出现大量 `MOVED`、连接失败或请求变慢。Lettuce 提供两种互补的刷新方式：**自适应刷新**和**周期刷新**。

##### 4.1 自适应刷新（adaptive）

自适应刷新由命令执行过程中观察到的事件触发，Lettuce 中称为 `RefreshTrigger`：

| 触发器 | 触发时机 |
| --- | --- |
| `MOVED_REDIRECT` | 收到 `MOVED` 重定向，说明槽位归属已变化 |
| `ASK_REDIRECT` | 收到 `ASK` 重定向，说明正在发生槽位迁移 |
| `PERSISTENT_RECONNECTS` | 对某个节点的重连次数达到阈值（默认 5 次），通常意味着节点已经故障 |
| `UNKNOWN_NODE` | 命令要发往的节点不在本地拓扑中 |
| `UNCOVERED_SLOT` | 本地拓扑中找不到槽位对应的节点 |

触发后会异步加载最新拓扑，并切换 `Partitions`。为了避免集群大面积故障时所有客户端同时疯狂刷新，自适应刷新有频率限制：`adaptiveRefreshTriggersTimeout` 默认 30 秒，同一个时间窗口内最多刷新一次。

Spring Boot 的配置非常简单：

```yaml
spring:
  data:
    redis:
      lettuce:
        cluster:
          refresh:
            adaptive: true
```

`adaptive: true` 等价于 Lettuce 的 `enableAllAdaptiveRefreshTriggers()`，会开启上面全部触发器。如果只想开启部分触发器，或者调整 30 秒的频率限制，需要通过 Java 配置（见 4.4）。

自适应刷新的优点是“按需”，平时没有额外开销；缺点是只有命令“撞上”变化时才会触发。如果某个槽位长时间没有请求，客户端可能一直保留旧拓扑。

##### 4.2 周期刷新（periodic）

周期刷新按照固定间隔在后台加载拓扑，不依赖命令是否遇到重定向：

```yaml
spring:
  data:
    redis:
      lettuce:
        cluster:
          refresh:
            period: 60s
```

* `period` 不配置时，周期刷新是关闭的（Lettuce 默认 `DEFAULT_PERIODIC_REFRESH_ENABLED = false`）；
* 配置后对应 `enablePeriodicRefresh(Duration)`；如果只调用 `enablePeriodicRefresh()` 而不指定周期，Lettuce 默认使用 60 秒；
* 周期刷新可以保证即使没有请求命中变化，客户端最终也能收敛到新拓扑，适合低峰期流量少、或者对故障恢复时间敏感的场景；
* 周期不宜过短。每次刷新都要向节点发送 `CLUSTER NODES` 并解析、比对拓扑，节点多、客户端多时，过短的周期会给集群带来额外压力。一般 30 秒到 5 分钟即可；如果已经开启自适应刷新，周期可以适当放长（如 60 秒）。

##### 4.3 拓扑发现的数据源：dynamic-refresh-sources

```yaml
spring:
  data:
    redis:
      lettuce:
        cluster:
          refresh:
            dynamic-refresh-sources: true
```

* `true`（默认）：向当前已知的所有节点查询拓扑，再按照多数派等策略选出一份一致的视图。容错性更好，但每次刷新会向多个节点发请求；
* `false`：只向最初的种子节点查询。请求更少，但如果种子节点本身信息过期（例如它和集群其他部分发生了网络分区），可能拿到旧拓扑。

绝大多数场景保持默认 `true` 即可；只有在种子节点非常稳定、且希望减少刷新请求量时，才考虑设为 `false`。

##### 4.4 用 Java 配置自定义刷新策略

Spring Boot 暴露的刷新配置只有 `adaptive`、`period`、`dynamic-refresh-sources` 三个开关，无法选择具体的触发器，也不能调整自适应刷新的频率限制。需要更细粒度控制时，可以注册一个 `LettuceClientConfigurationBuilderCustomizer`：

```java
import io.lettuce.core.cluster.ClusterClientOptions;
import io.lettuce.core.cluster.ClusterTopologyRefreshOptions;
import io.lettuce.core.cluster.ClusterTopologyRefreshOptions.RefreshTrigger;
import org.springframework.boot.autoconfigure.data.redis.LettuceClientConfigurationBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Duration;

@Configuration
public class LettuceClusterConfig {

    @Bean
    public LettuceClientConfigurationBuilderCustomizer lettuceClusterCustomizer() {
        return builder -> {
            ClusterTopologyRefreshOptions refreshOptions = ClusterTopologyRefreshOptions.builder()
                    // 周期刷新，60 秒一次
                    .enablePeriodicRefresh(Duration.ofSeconds(60))
                    // 只开启需要的自适应触发器
                    .enableAdaptiveRefreshTrigger(
                            RefreshTrigger.MOVED_REDIRECT,
                            RefreshTrigger.ASK_REDIRECT,
                            RefreshTrigger.PERSISTENT_RECONNECTS,
                            RefreshTrigger.UNKNOWN_NODE,
                            RefreshTrigger.UNCOVERED_SLOT)
                    // 自适应刷新的最小间隔
                    .adaptiveRefreshTriggersTimeout(Duration.ofSeconds(30))
                    // 重连多少次后认为节点异常
                    .refreshTriggersReconnectAttempts(5)
                    // 从所有已知节点获取拓扑
                    .dynamicRefreshSources(true)
                    // 刷新后关闭已经从拓扑中移除的节点的连接
                    .closeStaleConnections(true)
                    .build();

            // customizer 执行时，Boot 已经根据 spring.data.redis.* 生成好了 ClusterClientOptions，
            // 先取出来，避免从零开始构造
            ClusterClientOptions current = builder.build().getClientOptions()
                    .filter(ClusterClientOptions.class::isInstance)
                    .map(ClusterClientOptions.class::cast)
                    .orElseGet(ClusterClientOptions::create);

            // mutate 会复制现有配置：connect-timeout 生成的 SocketOptions、timeoutOptions
            // 以及其它 cluster 参数都会保留，这里只覆盖拓扑刷新
            builder.clientOptions(current.mutate()
                    .topologyRefreshOptions(refreshOptions)
                    .build());
        };
    }
}
```

**注意：** `LettuceClientConfigurationBuilderCustomizer` 在 Boot 设置完 `clientOptions` 之后执行。如果直接 `builder.clientOptions(ClientOptions.builder()...)` 从零构造，会把 Boot 根据 `connect-timeout` 生成的 `SocketOptions`、`timeoutOptions`，以及集群下由 `spring.data.redis.lettuce.cluster.refresh.*` 生成的拓扑刷新配置全部覆盖掉。上面的写法先用 `builder.build().getClientOptions()` 取出当前配置，再调用它的 `mutate()` 复制一份，只改需要改的项（`ClusterClientOptions.builder(current)` 对集群配置来说效果相同，内部也是走 `mutate()`）。

##### 4.5 验证拓扑刷新是否生效

可以通过以下方式确认刷新在工作：

* 打开 Lettuce 的调试日志：

  ```yaml
  logging:
    level:
      io.lettuce.core.cluster.ClusterTopologyRefreshScheduler: debug
  ```

  刷新时会看到 `ClusterTopologyRefreshTask requesting partitions from ...` 之类的日志；刷新失败会打印 `Cannot refresh Redis Cluster topology` 的 WARN 日志。

* 订阅 Lettuce 的事件总线，处理 `ClusterTopologyChangedEvent`（拓扑变化）和 `AdaptiveRefreshTriggeredEvent`（自适应刷新被触发），把它们记录到日志或监控指标中。

* 模拟故障转移：停掉一个 master，观察日志中是否出现拓扑刷新，以及后续命令是否不再返回 `MOVED`。可以配合前面“验证是否故障转移”的步骤一起做。

#### 5. TCP keepalive 与 TCP_USER_TIMEOUT 配置

Lettuce 的连接是长连接：共享连接会一直存活，连接池里的连接也会被复用很久。中间如果隔着 NAT、防火墙、负载均衡器，空闲连接可能被静默丢弃，而客户端要等到下一次读写才会发现；某些情况下写出去的数据一直没有 ACK，请求会一直挂到命令超时。TCP 层的两个机制专门处理这类问题：

| 机制 | 作用范围 | 解决的问题 |
| --- | --- | --- |
| `SO_KEEPALIVE` + `TCP_KEEPIDLE`/`TCP_KEEPINTVL`/`TCP_KEEPCNT` | 空闲连接 | 连接空闲一段时间后，内核定期发探测包，确认对端还活着 |
| `TCP_USER_TIMEOUT`（RFC 5482） | 已发送但未被 ACK 的数据 | 数据在指定时间内一直没有被确认，内核直接关闭连接，避免请求无限等待 |

两者的区别：keepalive 只在连接**空闲**时探测；`TCP_USER_TIMEOUT` 针对**有数据在途但收不到 ACK** 的场景，能更快发现半开连接（例如对端机器宕机、网络中断但本端还没收到 FIN/RST）。实际配置时通常一起打开。

和前面的自定义器一样，这里也要用 `mutate` 的方式在 Boot 已有配置上做增量修改：

```java
import io.lettuce.core.ClientOptions;
import io.lettuce.core.SocketOptions;
import org.springframework.boot.autoconfigure.data.redis.LettuceClientConfigurationBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.time.Duration;

@Configuration
public class LettuceTcpOptionsConfig {

    @Bean
    public LettuceClientConfigurationBuilderCustomizer lettuceTcpOptionsCustomizer() {
        return builder -> {
            // 取 Spring Boot已经生成的 ClientOptions（集群下实际是 ClusterClientOptions）
            ClientOptions current = builder.build().getClientOptions().orElse(null);
            if (current == null) {
                return;
            }

            // 在现有 SocketOptions 上复制，保留 spring.data.redis.connect-timeout 生成的连接超时
            SocketOptions socketOptions = current.getSocketOptions().mutate()
                    .keepAlive(SocketOptions.KeepAliveOptions.builder()
                            // 开启 SO_KEEPALIVE
                            .enable(true)
                            // 空闲 30 秒后开始探测（默认 2 小时）
                            .idle(Duration.ofSeconds(30))
                            // 探测间隔 10 秒（默认 75 秒）
                            .interval(Duration.ofSeconds(10))
                            // 连续 3 次探测无响应则判定连接断开（默认 9 次）
                            .count(3)
                            .build())
                    .tcpUserTimeout(SocketOptions.TcpUserTimeoutOptions.builder()
                            // 开启 TCP_USER_TIMEOUT
                            .enable(true)
                            // 已发送数据 30 秒未被 ACK 就关闭连接（默认 7875 秒）
                            .tcpUserTimeout(Duration.ofSeconds(30))
                            .build())
                    .build();

            // mutate 会复制 ClientOptions 的其余属性（timeoutOptions、拓扑刷新等），只替换 socketOptions
            builder.clientOptions(current.mutate()
                    .socketOptions(socketOptions)
                    .build());
        };
    }
}
```

注意 `KeepAliveOptions` 和 `TcpUserTimeoutOptions` 都是 `SocketOptions` 的**嵌套类**（`SocketOptions.KeepAliveOptions`、`SocketOptions.TcpUserTimeoutOptions`），不存在 `io.lettuce.core.KeepAliveOptions` 这样的顶层类，导入时别写错。

参数说明：

| 参数 | 对应内核选项 | Lettuce 默认值 | 说明 |
| --- | --- | --- | --- |
| `enable(true)` | `SO_KEEPALIVE` | 关闭 | 打开 TCP keepalive |
| `idle` | `TCP_KEEPIDLE` | 2 小时 | 连接空闲多久后发第一个探测包 |
| `interval` | `TCP_KEEPINTVL` | 75 秒 | 相邻探测包的间隔 |
| `count` | `TCP_KEEPCNT` | 9 次 | 连续多少次探测无响应后关闭连接 |
| `tcpUserTimeout` | `TCP_USER_TIMEOUT` | 7875 秒（默认关闭） | 已发送数据未被 ACK 的最长时间 |

取值没有通用答案，要结合链路上最短的"空闲超时"来定。例如负载均衡器的空闲超时是 60 秒，可以设置 `idle + interval × count = 30 + 10 * 3`，让 keepalive 在 60 秒左右完成判定；`tcpUserTimeout` 取 30 秒，比 keepalive 更早发现"写出去没有回应"的连接。数值过小会在网络抖动时误杀连接，过大则失去意义。

几个注意点：

* 这些是**连接级**的 socket 选项，客户端创建的每一条物理连接（共享连接、阻塞命令的专用连接、集群各节点的连接）都会应用；修改后需要重启应用；
* **扩展 keepalive 需要平台支持**：`idle`/`interval`/`count` 只在 epoll、io_uring，或 Java 11+ 的 NIO 上生效（macOS 的 kqueue 不支持）。Lettuce 6.x 在不支持时会`ConnectionBuilder`类会打印 `Cannot apply extended TCP keepalive options to channel`的 WARN 日志，不会报错；(日志需要lettuce初始化时才会打印，项目启动时若没有看到则发送一个redis命令再观察)
* `TCP_USER_TIMEOUT` 只在 epoll 或 io_uring 上生效，即使是高版本JDK的NIO也没有支持，classpath 里需要有 Netty 的 native transport（如 `netty-transport-native-epoll`），否则 Lettuce 会退回 NIO，选项不生效；同时`ConnectionBuilder`类会打印`Cannot apply TCP User Timeout options to channel`的Warn日志。(日志需要lettuce初始化时才会打印，项目启动时若没有看到则发送一个redis命令再观察)
* 用 `ClientOptions.mutate()` / `SocketOptions.mutate()` 而不是新建 builder，原因和上一节一样：Boot 已经把 `connect-timeout`、`TimeoutOptions` 等写进了 `clientOptions`，从零构造会把它们丢掉。

**版本要求**

* `SocketOptions.KeepAliveOptions`：Lettuce 6.1 起提供。Spring Boot 2.7.18 管理的是 Lettuce 6.1.10.RELEASE，可以直接使用；
* `SocketOptions.TcpUserTimeoutOptions`：Lettuce **6.2.7** 才引入（该类的 builder 方法标注 `@since 6.2.7`）。Spring Boot 2.7.18 自带的 6.1.10 里没有这个类，必须手动升级 Lettuce：

```xml
<properties>
    <!-- 覆盖 Spring Boot 2.7.18 默认的 6.1.10.RELEASE -->
    <lettuce.version>6.3.2.RELEASE</lettuce.version>
</properties>
```

Spring Boot 3.x 的情况：3.0.13、3.1.12 管理的是 6.2.7（刚好可用），3.2 起是 6.3.x，也能直接使用。升级 Lettuce 后建议对连接、命令超时、拓扑刷新做一轮回归。

**相关依赖**

`netty-transport-native-epoll` **只支持 Linux**，不支持 Windows 和 macOS

```xml
<!-- linux x86-64 -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-epoll</artifactId>
    <classifier>linux-x86_64</classifier>
</dependency>

<!-- linux aarch_64 -->
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-epoll</artifactId>
    <classifier>linux-aarch_64</classifier>
</dependency>
```

验证是否生效：最直接的方式是看启动日志，Transport 不支持时会打印：

```text
Cannot apply TCP User Timeout options to channel type ...
Cannot apply extended TCP keepalive options to channel type ...
```

没有这两条 WARN，并且连接建立在 epoll/io_uring 上，说明选项已经应用。Linux 上还可以用 `ss -tio` 查看已建立连接的定时器信息，确认 keepalive 已打开。

#### 6. 推荐配置与小结

生产环境可以先用这样一套配置：

```yaml
spring:
  data:
    redis:
      client-type: lettuce
      cluster:
        nodes: 127.0.0.1:6381,127.0.0.1:6382,127.0.0.1:6383,127.0.0.1:6384,127.0.0.1:6385,127.0.0.1:6386
      password: 123456
      # 建立tcp连接的超时时间, lettuce默认是10秒
      connect-timeout: 3s
      # 同步模式的命令超时时间, lettuce默认是1分钟, 需要注意
      timeout: 5s
      lettuce:
        cluster:
          refresh:
          # 自适应刷新
          adaptive: true
          # 周期刷新
          period: 60s
          # 向当前已知的所有节点查询拓扑，再按照多数派等策略选出一份一致的视图
          dynamic-refresh-sources: true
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

再通过Java配置来设置`KeepAlive`以及`TcpUserTimeout`参数。

核心结论：

* **自适应刷新建议始终开启**，它是故障转移、槽位迁移后客户端快速收敛的主要手段；
* **周期刷新作为兜底**，按集群规模和客户端数量选择 30 秒到 5 分钟，不建议过短；
* **连接池不是越大越好**。Lettuce 依靠多路复用，普通命令共享连接；集群模式下池中的一个对象对应一整套到各节点的连接，`max-active` 会被放大到每个节点上；
* **连接池只对需要独占连接的操作生效**（阻塞命令、事务、pipeline、订阅），普通命令走共享连接、不经过池；决定 `max-active` 下限的是并发阻塞操作数，而不是普通命令的 QPS；
* **`max-wait` 要设置正数**，避免池耗尽时请求无限阻塞；
* **`max-redirects` 不宜过大**，3~5 次足够；频繁重定向说明拓扑或集群本身有问题，应该通过监控和日志排查，而不是靠加大重试次数掩盖。
* **长连接场景建议开启 TCP keepalive 与 `TCP_USER_TIMEOUT`**：前者探测空闲连接是否存活，后者限制未确认数据的等待时间；`TcpUserTimeoutOptions` 需要 Lettuce 6.2.7+（Boot 2.7.18 需手动升级），且仅在 epoll/io_uring 上生效。
