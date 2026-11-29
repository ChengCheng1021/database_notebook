# 1.Redis安装

```shell
下载地址：http://redis.io/download
安装步骤：
# 安装gcc
yum install gcc

# 把下载好的redis-5.0.3.tar.gz放在/usr/local文件夹下，并解压
wget http://download.redis.io/releases/redis-5.0.3.tar.gz
tar -zxvf redis-5.0.3.tar.gz
cd redis-5.0.3

# 进入到解压好的redis-5.0.3目录下，进行编译与安装
make

# 修改配置
daemonize yes  #后台启动
protected-mode no  #关闭保护模式，开启的话，只有本机才可以访问redis
# 需要注释掉bind
#bind 127.0.0.1（bind绑定的是自己机器网卡的ip，如果有多块网卡可以配多个ip，代表允许客户端通过机器的哪些网卡ip去访问，内网一般可以不配置bind，注释掉即可）

# 启动服务
src/redis-server redis.conf

# 验证启动是否成功 
ps -ef | grep redis 

# 进入redis客户端 
src/redis-cli 

# 退出客户端
quit

# 退出redis服务： 
（1）pkill redis-server 
（2）kill 进程号                       
（3）src/redis-cli shutdown 
```

# 2.相关数据结构

![image.png](assets/Redis核心数据结构与高性能原理-1.png)

​  

## 2.1 String

**常用命令**

```java
字符串常用操作

//存入字符串键值对
SET  key  value 

//批量存储字符串键值对
MSET  key  value [key value ...] 

//存入一个不存在的字符串键值对
SETNX  key  value 		

//获取一个字符串键值
GET  key 			

//批量获取字符串键值
MGET  key  [key ...]	 

//删除一个键
DEL  key  [key ...] 

//设置一个键的过期时间(秒)
EXPIRE  key  seconds

原子加减
//将key中储存的数字值加1
INCR  key 			

//将key中储存的数字值减1
DECR  key 	

//将key所储存的值加上increment
INCRBY  key  increment

//将key所储存的值减去decrement
DECRBY  key  decrement 

```

单值缓存

```java
SET  key  value 	
GET  key 
```

![image.png](assets/Redis核心数据结构与高性能原理-2.png)

对象缓存

```java
// 设置缓存
MSET  key value key value

// 获取缓存
MGET key key
```

![image.png](assets/Redis核心数据结构与高性能原理-3.png)

  

分布式锁

```java
// 设置分布式锁 1成功 0失败
SETNX key value

```

![image.png](assets/Redis核心数据结构与高性能原理-4.png)

**应用场景**

**计数器**

![image.png](assets/Redis核心数据结构与高性能原理-5.png)

  

```java
// 计数
INCR key 
```

![image.png](assets/Redis核心数据结构与高性能原理-6.png)

```java
// 减数
decr key
```

![image.png](assets/Redis核心数据结构与高性能原理-7.png)

**String类型帮助命令**

```java
help @string
```

![image.png](assets/Redis核心数据结构与高性能原理-8.png)

  

## 2.2 Hash

常用命令

```java
// 存储一个哈希表key的键值
HSET  key  field  value 			

// 存储一个不存在的哈希表key的键值       
HSETNX  key  field  value 		

// 在一个哈希表key中存储多个键值对    
HMSET  key  field  value  	

// 获取哈希表key对应的field键值   
HGET  key  field 

// 批量获取哈希表key中多个field键值
HMGET  key  field  	

// 删除哈希表key中的field键值    
HDEL  key  field   

// 返回哈希表key中field的数量    
HLEN  key

// 返回哈希表key中所有的键值    
HGETALL  key				

// 为哈希表key中field键的值加上增量increment    
HINCRBY  key  field  increment 		

```

对象缓存

```java
// 设置缓存
hmset user name:1 sole age:1 24

// 获取缓存
hmget user name:1 age:1
    
    
```

![image.png](assets/Redis核心数据结构与高性能原理-9.png)

**应用场景**

**电商购物车**

![image.png](assets/Redis核心数据结构与高性能原理-10.png)

1.  以用户id为key
2.  商品id为field
3.  商品数量为value

```java
// 添加商品
hset cart:1001 10088 1

// 增加数量
hincrby cart:1001 10088 1

// 商品总数
hlen cart:1001

// 删除商品 
hdel cart:1001 10088

// 获取购物车所有商品
hgetall cart:1001    
    
```

![image.png](assets/Redis核心数据结构与高性能原理-11.png)

帮助命令

```java
help @hash
```

![image.png](assets/Redis核心数据结构与高性能原理-12.png)

**Hash结构优缺点**

**优点：**

1.  同类数据归类整合储存，方便数据管理
2.  相比string操作消耗内存与cpu更小
3.  相比string储存更节省空间

**缺点：**

1.  过期功能不能使用在field上，只能用在key上
2.  Redis集群架构下不适合大规模使用

​  

## 2.3 List

![image.png](assets/Redis核心数据结构与高性能原理-13.png)

常用命令

```java
// 将一个或多个值value插入到key列表的表头(最左边)
LPUSH  key  value 

// 将一个或多个值value插入到key列表的表尾(最右边)    
RPUSH  key  value 	 	

// 移除并返回key列表的头元素    
LPOP  key			

// 移除并返回key列表的尾元素   
RPOP  key		

// 返回列表key中指定区间内的元素，区间以偏移量start和stop指定    
LRANGE  key  start  stop		

// 从key列表表头弹出一个元素，若列表中没有元素，阻塞等待timeout秒,如果timeout=0,一直阻塞等待
BLPOP  key    timeout	

// 从key列表表尾弹出一个元素，若列表中没有元素，阻塞等待timeout秒,如果timeout=0,一直阻塞等待    
BRPOP  key    timeout 	

```

**常用数据结构**

![image.png](assets/Redis核心数据结构与高性能原理-14.png)

Stack(栈) = LPUSH + LPOP

Queue(队列）= LPUSH + RPOP

Blocking MQ(阻塞队列）= LPUSH + BRPOP

  

**应用场景**

**微博消息和微信公号消息**

![image.png](assets/Redis核心数据结构与高性能原理-15.png)

```java
// 关注了MacTalk，备胎说车等大V

// MacTalk发微博，消息ID为sole
LPUSH  msg:user sole

// 查看最新微博消息
LRANGE  msg:user  0  4

```

![image.png](assets/Redis核心数据结构与高性能原理-16.png)

帮助命令

```java
help @list
```

![image.png](assets/Redis核心数据结构与高性能原理-17.png)

  

## 2.4 set

常用命令

```java
常用操作
// 往集合key中存入元素，元素存在则忽略,若key不存在则新建
SADD  key  member  			

// 从集合key中删除元素
SREM  key  member 
    
// 获取集合key中所有元素
SMEMBERS  key
    
// 获取集合key的元素个数
SCARD  key	
    
// 判断member元素是否存在于集合key中
SISMEMBER  key  member		

// 从集合key中选出count个元素，元素不从key中删除 
SRANDMEMBER  key  count

// 从集合key中选出count个元素，元素从key中删除    
SPOP  key  count				

运算操作
// 交集运算
SINTER  key

// 将交集结果存入新集合destination中    
SINTERSTORE  destination  key

// 并集运算    
SUNION  key

// 将并集结果存入新集合destination中
SUNIONSTORE  destination  key  	

// 差集运算    
SDIFF  key

// 将差集结果存入新集合destination中    
SDIFFSTORE  destination  key 		
  

```

**应用场景**

**抽奖**

![image.png](assets/Redis核心数据结构与高性能原理-18.png)

```java
// 点击参与抽奖加入集合
SADD key value

// 查看参与抽奖所有用户
SMEMBERS key	     

// 抽取count名中奖者
SRANDMEMBER key count / SPOP key count   
```

![image.png](assets/Redis核心数据结构与高性能原理-19.png)

**点赞**

![image.png](assets/Redis核心数据结构与高性能原理-20.png)

```java
// 点赞
SADD  like:{消息ID}  {用户ID}

// 取消点赞
SREM like:{消息ID}  {用户ID}

// 检查是否点赞
SISMEMBER  like:{消息ID}  {用户ID}

// 获取点赞列表
SMEMBERS like:{消息ID}

// 获取点赞用户数 
 SCARD like:{消息ID}
                
```

![image.png](assets/Redis核心数据结构与高性能原理-21.png)

**整合命令**

![image.png](assets/Redis核心数据结构与高性能原理-22.png)

```java
// 交集
SINTER set1 set2 set3  { c }

// 并集
SUNION set1 set2 set3  { a,b,c,d,e }

// 差集 以第一个key为准
SDIFF set1 set2 set3  { a	 }

```

  

**好友关注模型/电商产品筛选**

**​**  

![image.png](assets/Redis核心数据结构与高性能原理-23.png)

```java
SADD  brand:huawei  P40
    
SADD  brand:xiaomi  mi-10
    
SADD  brand:iPhone iphone12
    
SADD os:android  P40  mi-10
    
SADD cpu:brand:intel  P40  mi-10
    
SADD ram:8G  P40  mi-10  iphone12

SINTER  os:android  cpu:brand:intel  ram:8G   {P40，mi-10}

```

帮助命令

```java
help @set
```

## 2.5 zset

常用命令

```java
常用操作
// 往有序集合key中加入带分值元素
ZADD key score member 	
    
// 从有序集合key中删除元素    
ZREM key member 	

// 返回有序集合key中元素member的分值    
ZSCORE key member 			

// //为有序集合key中元素member的分值加上increment      
ZINCRBY key increment member

// 返回有序集合key中元素个数   
ZCARD key	

// 正序获取有序集合key从start下标到stop下标的元素 
ZRANGE key start stop 

// 倒序获取有序集合key从start下标到stop下标的元素    
ZREVRANGE key start stop 	

集合操作
// 并集操作
ZUNIONSTORE destkey numkeys key

// 交集操作
ZINTERSTORE destkey numkeys key   
    
```

**应用场景**

**排行榜**

![image.png](assets/Redis核心数据结构与高性能原理-24.png)

```java
// 点击新闻
ZINCRBY  hotNews:20190819  1  守护香港

// 展示当日排行前十
ZREVRANGE hotNews:20190819 0 9 WITHSCORES   

// 七日搜索榜单计算
ZUNIONSTORE  hotNews:20190813-20190819  7 hotNews:20190813  hotNews:20190814... hotNews:20190819

// 展示七日排行前十
ZREVRANGE hotNews:20190813-20190819  0  9  WITHSCORES
```

![image.png](assets/Redis核心数据结构与高性能原理-25.png)

![image.png](assets/Redis核心数据结构与高性能原理-26.png)

  

**帮助命令**

```java
help @sorted_set
```

![image.png](assets/Redis核心数据结构与高性能原理-27.png)

  

# 3.**Redis的单线程和高性能**

### **3.1 Redis是单线程吗？**

Redis 的单线程主要是指 Redis 的网络 IO 和键值对读写是由一个线程来完成的，这也是 Redis 对外提供键值存储服务的主要流程。但 Redis 的其他功能，比如持久化、异步删除、集群数据同步等，其实是由额外的线程执行的。

### **3.2 Redis 单线程为什么还能这么快？**

因为它所有的数据都在**内存**中，所有的运算都是内存级别的运算，而且单线程避免了多线程的切换性能损耗问题。正因为 Redis 是单线程，所以要小心使用 Redis 指令，对于那些耗时的指令(比如keys)，一定要谨慎使用，一不小心就可能会导致 Redis 卡顿。

### **3.3 Redis 单线程如何处理那么多的并发客户端连接？**

Redis的**IO多路复用**：redis利用epoll来实现IO多路复用，将连接信息和事件放到队列中，依次放到文件事件分派器，事件分派器将事件分发给事件处理器。

![image.png](assets/Redis核心数据结构与高性能原理-28.png)

```java
# 查看redis支持的最大连接数，在redis.conf文件中可修改，# maxclients 10000
127.0.0.1:6379> CONFIG GET maxclients
    ##1) "maxclients"
    ##2) "10000"
```

### 3.4 其他高级命令

**keys：全量遍历键**，用来列出所有满足特定正则字符串规则的key，当redis数据量比较大时，性能比较差，要避免使用

![image.png](assets/Redis核心数据结构与高性能原理-29.png)

  

**scan：渐进式遍历键**

```java
SCAN cursor [MATCH pattern] [COUNT count] 
```

scan 参数提供了三个参数，第一个是 cursor 整数值(hash桶的索引值)，第二个是 key 的正则模式，第三个是一次遍历的key的数量(参考值，底层遍历的数量不一定)，并不是符合条件的结果数量。第一次遍历时，cursor 值为 0，然后将返回结果中第一个整数值作为下一次遍历的 cursor。一直遍历到返回的 cursor 值为 0 时结束。

注意：但是scan并非完美无瑕， 如果在scan的过程中如果有键的变化（增加、 删除、 修改） ，那么遍历效果可能会碰到如下问题： 新增的键可能没有遍历到， 遍历出了重复的键等情况， 也就是说scan并不能保证完整的遍历出来所有的键， 这些是我们在开发时需要考虑的。

![image.png](assets/Redis核心数据结构与高性能原理-30.png)

**Info：查看redis服务运行信息，分为 9 大块，每个块都有非常多的参数，这 9 个块分别是:**

Server 服务器运行的环境参数

Clients 客户端相关信息

Memory 服务器运行内存统计数据

Persistence 持久化信息

Stats 通用统计数据

Replication 主从复制相关信息

CPU CPU 使用情况

Cluster 集群信息

KeySpace 键值对统计数量信息

![image.png](assets/Redis核心数据结构与高性能原理-31.png)

```java
connected_clients:2                  # 正在连接的客户端数量

instantaneous_ops_per_sec:789        # 每秒执行多少次指令

used_memory:929864                   # Redis分配的内存总量(byte)，包含redis进程内部的开销和数据占用的内存
used_memory_human:908.07K            # Redis分配的内存总量(Kb，human会展示出单位)
used_memory_rss_human:2.28M          # 向操作系统申请的内存大小(Mb)（这个值一般是大于used_memory的，因为Redis的内存分配策略会产生内存碎片）
used_memory_peak:929864              # redis的内存消耗峰值(byte)
used_memory_peak_human:908.07K       # redis的内存消耗峰值(KB)

maxmemory:0                         # 配置中设置的最大可使用内存值(byte),默认0,不限制，一般配置为机器物理内存的百分之七八十，需要留一部分给操作系统
maxmemory_human:0B                  # 配置中设置的最大可使用内存值
maxmemory_policy:noeviction         # 当达到maxmemory时的淘汰策略
```