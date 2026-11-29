**多级缓存架构**

![image.png](assets/Redis缓存设计-1.png)

  

# 1.缓存穿透

缓存穿透是指查询一个根本不存在的数据， 缓存层和存储层都不会命中。恶意或非恶意地请求一个不存在于缓存中也不存在于后端数据存储系统中的数据，导致大量请求直接访问后端数据存储系统，造成不必要的资源浪费和系统负担。 通常出于容错的考虑， 如果从存储层查不到数据则不写入缓存层。

缓存穿透将导致不存在的数据每次请求都要到存储层去查询， 失去了缓存保护后端存储的意义。

造成缓存穿透的基本原因有两个：

第一， 自身业务代码或者数据出现问题。

第二， 一些恶意攻击、 爬虫等造成大量空命中。

缓存穿透问题解决方案：

**1.缓存空对象：即使某些数据在后端不存在，也在缓存中存储一个特殊值，表示该数据不存在。这样即使有穿透请求，也能命中缓存，减少对后端的直接访问**

```java
String get(String key) {
    // 从缓存中获取数据
    String cacheValue = cache.get(key);
    // 缓存为空
    if (StringUtils.isBlank(cacheValue)) {
        // 从存储中获取
        String storageValue = storage.get(key);
        cache.set(key, storageValue);
        // 如果存储数据为空， 需要设置一个过期时间(300秒)
        if (storageValue == null) {
            cache.expire(key, 60 * 5);
        }
        return storageValue;
    } else {
        // 缓存非空
        return cacheValue;
    }
}
```

**2.布隆过滤器:隆过滤器是一种快速判断某个元素是否存在于集合中的数据结构。在缓存层使用布隆过滤器可以快速拦截掉一些不存在于后端存储的无效请求，从而减轻后端负担。**当布隆过滤器说**某个值存在时，这个值可能不存在；当它说不存在时，那就肯定不存在。**

![image.png](assets/Redis缓存设计-2.png)

布隆过滤器就是**一个大型的位数组和几个不一样的无偏 hash 函数**。所谓无偏就是能够把元素的 hash 值算得比较均匀。

向布隆过滤器中添加 key 时，会使用多个 hash 函数对 key 进行 hash 算得一个整数索引值然后对位数组长度进行取模运算得到一个位置，每个 hash 函数都会算得一个不同的位置。再把位数组的这几个位置都置为 1 就完成了 add 操作。

向布隆过滤器询问 key 是否存在时，跟 add 一样，也会把 hash 的几个位置都算出来，看看位数组中这几个位置是否都为 1，只要有一个位为 0，那么说明布隆过滤器中这个key 不存在。如果都是 1，这并不能说明这个 key 就一定存在，只是极有可能存在，因为这些位被置为 1 可能是因为其它的 key 存在所致。如果这个位数组长度比较大，存在概率就会很大，如果这个位数组长度比较小，存在概率就会降低。

这种方法适用于数据命中不高、 数据相对固定、 实时性低（通常是数据集较大） 的应用场景， 代码维护较为复杂， 但是**缓存空间占用很少**。

可以用redisson实现布隆过滤器，引入依赖：

```xml
<dependency>
   <groupId>org.redisson</groupId>
   <artifactId>redisson</artifactId>
   <version>3.6.5</version>
</dependency>
```
```java
public class RedissonBloomFilter {

    public static void main(String[] args) {
        Config config = new Config();
        config.useSingleServer().setAddress("redis://localhost:6379");
        //构造Redisson
        RedissonClient redisson = Redisson.create(config);

        RBloomFilter<String> bloomFilter = redisson.getBloomFilter("nameList");
        //初始化布隆过滤器：预计元素为100000000L,误差率为3%,根据这两个参数会计算出底层的bit数组大小
        bloomFilter.tryInit(100000000L,0.03);
        //将zhuge插入到布隆过滤器中
        bloomFilter.add("test2");

        //判断下面号码是否在布隆过滤器中
        System.out.println(bloomFilter.contains("test"));//false
        System.out.println(bloomFilter.contains("test1"));//false
        System.out.println(bloomFilter.contains("test2"));//true
    }
}
```

**使用布隆过滤器需要把所有数据提前放入布隆过滤器，并且在增加数据时也要往布隆过滤器里放，布隆过滤器缓存过滤伪代码：**

```java
//初始化布隆过滤器
RBloomFilter<String> bloomFilter = redisson.getBloomFilter("nameList");
//初始化布隆过滤器：预计元素为100000000L,误差率为3%
bloomFilter.tryInit(100000000L,0.03);
        
//把所有数据存入布隆过滤器
void init(){
    for (String key: keys) {
        bloomFilter.put(key);
    }
}

String get(String key) {
    // 从布隆过滤器这一级缓存判断下key是否存在
    Boolean exist = bloomFilter.contains(key);
    if(!exist){
        return "";
    }
    // 从缓存中获取数据
    String cacheValue = cache.get(key);
    // 缓存为空
    if (StringUtils.isBlank(cacheValue)) {
        // 从存储中获取
        String storageValue = storage.get(key);
        cache.set(key, storageValue);
        // 如果存储数据为空， 需要设置一个过期时间(300秒)
        if (storageValue == null) {
            cache.expire(key, 60 * 5);
        }
        return storageValue;
    } else {
        // 缓存非空
        return cacheValue;
    }
}
```

⚠️**注意：布隆过滤器不能删除数据，如果要删除得重新初始化数据。**

**​**  

# 2.缓存失效(击穿)

缓存击穿指：非常热门的缓存数据突然失效，可能导致大量请求同时穿透缓存直达数据库，可能会造成数据库瞬间压力过大甚至挂掉。

产生原因:

1.  热点数据缓存失效： 当一个热点数据在缓存中突然失效，而这个数据的访问非常频繁，大量的请求在失效后同时访问该数据。
2.  并发请求冲击： 大量的并发请求同时访问某个数据，而该数据在缓存中不存在或已经过期，导致这些请求都需要去后端获取数据。

​  

**解决措施：**

热点数据永不过期策略： 对于一些非常热门的数据，可以设置缓存永不过期，但要注意手动更新这些数据，以保持数据的实时性。冷门数据也设置一个果断失效时间，让其不会过长的占用缓存资源.

```java
String get(String key) {
    // 从缓存中获取数据
    String cacheValue = cache.get(key);
    // 缓存为空
    if (StringUtils.isBlank(cacheValue)) {
        // 从存储中获取
        String storageValue = storage.get(key);
        cache.set(key, storageValue);
        //设置一个过期时间(300到600之间的一个随机数)
        int expireTime = new Random().nextInt(300)  + 300;
        if (storageValue == null) {
            cache.expire(key, expireTime);
        }
        return storageValue;
    } else {
        // 缓存非空
        return cacheValue;
    }
}
```

互斥锁（Mutex）机制： 在缓存失效的时候，可以使用互斥锁来防止多个请求同时访问后端数据存储系统，只允许一个请求去重新加载数据，其他请求等待。

异步加载缓存： 在缓存失效时，可以使用异步任务来加载缓存，而不是同步地去获取后端数据，从而减少请求的响应时间。

# 3.**缓存雪崩**

缓存雪崩是指在一个缓存系统中，大量缓存数据在同一时间突然失效或过期，导致大量的请求直接访问后端数据存储系统，从而导致后端系统压力骤增，甚至可能导致系统崩溃。

产生原因:

1.  大规模缓存失效： 当缓存中的大量数据同时失效时，所有对这些缓存数据的请求都会落到后端数据库或其他数据存储上，导致瞬时的高并发访问，压垮数据库或数据存储系统。
2.  数据库压力过大： 如果缓存失效后，大量请求直接访问数据库，而数据库无法承受如此高的并发请求，也会导致系统响应变慢或崩溃。
3.  缓存服务器故障： 缓存系统的服务器出现故障或宕机，导致无法提供缓存服务，请求直接访问后端系统。

解决方案:

1.  合理设置缓存过期时间： 缓存数据的过期时间最好分散开来，避免大量缓存在同一时间过期。
2.  限流和熔断： 对缓存失效时的请求进行限流或者使用熔断机制，避免过多请求同时访问后端数据存储。比如使用Sentinel或Hystrix限流降级组件。
3.  多级缓存： 使用多级缓存体系，例如在缓存层之上再加一层CDN，或者使用本地缓存和分布式缓存结合，减少缓存失效的影响范围。
4.  使用热点数据预加载： 在系统低峰期或启动时，预先加载热点数据到缓存中，避免在高峰期缓存失效时大量请求直接访问后端。
5.  缓存数据永不过期策略： 对于一些不经常变动的数据，可以设置永不过期，但要注意手动更新这些数据，以保持数据的实时性。

​  

# 4.热点缓存key重建优化

热点缓存键重建优化是指针对缓存中的热点数据（被频繁访问的数据）在缓存失效后，如何高效地重新构建缓存，以减少对后端数据存储的压力和提高系统性能

  

1.  使用自动刷新： 当缓存失效时，不要立即重新请求后端数据进行缓存重建，而是可以使用自动刷新策略。在获取数据时，如果发现缓存即将过期，就触发后台任务异步地重新获取数据并更新缓存，从而保持缓存的实时性。
2.  异步重建： 在缓存失效时，可以使用异步任务来处理重建过程，不阻塞当前请求。通过将需要重建的缓存键放入消息队列中，后台的工作线程从队列中获取需要重建的键，并请求后端数据，更新缓存。
3.  数据预加载： 在系统低峰期或启动时，预先加载热点数据到缓存中，减少在高峰期缓存失效时的重建压力。
4.  限制重建并发数： 针对同一缓存键的重建操作，可以限制并发数，避免过多的请求同时去后端获取数据，从而导致后端压力增加。

**DCL(double check lock) 双重检测锁解决热点缓存并发重建问题**

```java
RLock hotCacheLock = redisson.getLock(LOCK_PRODUCT_HOT_CACHE_PREFIX + productId);
hotCacheLock.lock();
try {
    productStr = redisUtil.get(productCacheKey);
    if (!StringUtils.isEmpty(productStr)) {
        if (EMPTY_CACHE.equals(productStr)) {
            redisUtil.expire(productCacheKey, genEmptyCacheTimeout(), TimeUnit.SECONDS);
            return new Product();
        }
        product = JSON.parseObject(productStr, Product.class);
        // 读延期
        redisUtil.expire(productCacheKey, genProductCacheTimeout(), TimeUnit.SECONDS); 
        return product;
    }

    product = productDao.get(productId);
    if (product != null) {
        redisUtil.set(productCacheKey, JSON.toJSONString(product),
                genProductCacheTimeout(), TimeUnit.SECONDS);
        productMap.put(productCacheKey, product);
    } else {
        redisUtil.set(productCacheKey, EMPTY_CACHE, genEmptyCacheTimeout(), TimeUnit.SECONDS);
    }
} finally {
    hotCacheLock.unlock();
}
```

# 5.缓存与数据库数据不一致

1.  缓存过期失效： 缓存数据设置了过期时间，当缓存过期后，如果此时有请求访问该数据，可能会从后端数据库重新加载数据，但数据库中的数据可能已经被修改，导致缓存和数据库数据不一致。
2.  数据更新频繁： 如果一个数据在缓存中设置了较长的过期时间，而数据库中的数据频繁更新，就会出现缓存中的数据过时的情况。
3.  并发更新问题： 当多个请求同时对同一份数据进行更新时，可能会导致并发更新问题，其中一次更新可能会被覆盖，导致缓存与数据库数据不同步。
4.  缓存写入失败： 在某些情况下，缓存写入可能会失败，导致缓存中的数据没有被更新，而数据库中的数据已经改变。
5.  数据库错误： 如果数据库操作出现异常，例如写入失败或回滚操作，可能导致数据库中的数据与缓存中的数据不一致。

![image.png](assets/Redis缓存设计-3.png)

![image.png](assets/Redis缓存设计-4.png)

解决措施：

对于并发几率很小的数据(如个人维度的订单数据、用户数据等)，这种几乎不用考虑这个问题，很少会发生缓存不一致，可以给缓存数据加上过期时间，每隔一段时间触发读的主动更新即可。

就算并发很高，如果业务上能容忍短时间的缓存数据不一致(如商品名称，商品分类菜单等)，缓存加上过期时间依然可以解决大部分业务对于缓存的要求。

如果不能容忍缓存数据不一致,可以通过加**分布式读写锁**保证并发读写或写写的时候按顺序排好队，**读读的时候相当于无锁**。

延迟双删,首先删除缓存中的数据，然后再设置一个短暂的过期时间来防止瞬间的高并发访问直接访问后端数据库,延迟双删并不是适用于所有场景的通用解决方案,延迟时间不好考虑

Cache-Aside模式： 在Cache-Aside模式中

-   **读的时候**，先读缓存，缓存没有的话，就读数据库，然后取出数据后放入缓存，同时返回响应。
-   **更新的时候**，先更新数据库，然后再删除缓存。

也可以用阿里开源的canal通过监听数据库的binlog日志及时的去修改缓存，但是引入了新的中间件，增加了系统的复杂度。

![image.png](assets/Redis缓存设计-5.png)

**总结：**

以上我们针对的都是**读多写少**的情况加入缓存提高性能，如果**写多读多**的情况又不能容忍缓存数据不一致，那就没必要加缓存了，可以直接操作数据库。当然，如果数据库抗不住压力，还可以把缓存作为数据读写的主存储，异步将数据同步到数据库，数据库只是作为数据的备份。

放入缓存的数据应该是对实时性、一致性要求不是很高的数据。切记不要为了用缓存，同时又要保证绝对的一致性做大量的过度设计和控制，增加系统复杂性！