## InnoDB存储引擎
InnoDB存储引擎最早由Innobase Oy公司开发, 其特点是支持ACID事务(InnoDB并不是第一款支持事务的存储引擎,BDB才是,但现在已停止开发),行锁设计, 支持MVCC,支持外键,提供一致性非锁定读, 同时被设计用来最有效利用和使用CPU及内存

### InnoDB版本
![innodb-version](attachment/img/2/innodb-version.png)

### InnoDB体系架构
![innodb-structure](attachment/img/2/innodb-structure.png)

从上图可以看出, InnoDB存储引擎有多个内存块,组成一个大的内存池,负责如下工作:
- 维护所有进程/线程需要访问的多个内部数据结构
- 缓存磁盘数据, 方便快速读取
- 重做日志(redo log)缓存
- ......

#### 后台线程
InnoDB的后台线程有多个不同的类型,分别处理不同的任务

##### Master Thread
Master Thread负责将缓存池中的数据异步刷新到磁盘中,包括数据的一致性, 包括脏页, 合并插入缓存(INSERT_BUFFER),UNDO页的回收

##### IO Thread
IO Thread采用异步AIO的方式来实现数据的读写请求. InnoDB 1.0版本中共有4个IO Thread: write, read, insert_buffer和log. 在1.0.x版本中, read和write io线程增加到4个, 并可使用`innodb_read_io_threads`和`innodb_write_io_threads`参数设置和查看
```shell
show variables like 'innodb_%io_threads';
```

##### Purge Thread
Purge Thread 用于回收已经使用并分配的undo(undo用于数据回滚)页. 在InnoDB1.1之前的版本, 此工作在Master Thread中完成, 在InnoDB1.1之后的版本中, 此工作独立在Purge Thread中完成, 以便于减轻Master Thread的压力. InnoDB1.1的版本只允许存在一个Purge Thread, 但到了InnoDB1.2的版本中,运行存储多个.
```shell
show variables like 'innodb_purge_threads';
```

##### Page Cleaner Thread
此线程在InnoDB1.2.x版本中引入, 用于将之前版本中原本在Master Thread中脏页的刷新操作放在此线程中执行

#### 缓存池
缓存池对于数据的读取操作是先将数据页面从磁盘读取出放入缓存池(此过程称之为将页面FIX到缓存池),再响应读请求. 下次如果读取相同的页, 则直接从缓存池中获取(称之为命中); 对数据的写操作则是先写入缓存池, 再以一定的频率(CHECKPOINT点)写入到磁盘中

可通过
```shell
show variables like 'innodb_buffer_pool_size';
```
查看缓存池的大小

缓存池缓存的数据页类型有索引页, 数据页, undo页, 插入缓存(INSERT_BUFFER), 自适应哈希索引, InnoDB存储的锁信息等等

![innodb-bufferpool-data-type](attachment/img/2/innodb-bufferpool-data-type.png)

从InnoDB 1.0.x版本开始, 运行存在多个缓存池实例
```shell
show variables like 'innodb_buffer_pool_instances';
```

缓冲池的刷新策略类似于LRU(Latest Recent Used 最近最少使用)策略, 但做了优化: 新读取到的页面不是放在LRU列表的头部, 而是放在midpoint位置(midpoint之前的列表称为new列表, midpoint之后的列表称为old列表). 这个位置可通过
```shell
show variables like 'innodb_old_blocks_pct';
```
来查看(一般为LRU列表尾端的37%的位置, 这样是为了防止一次全表扫描会刷新掉原来的热点数据). 同时, InnoDB提供了另一个参数`innodb_old_blocks_time`表示页读取到midpoint位置后需要等待多久才会被加入到new列表中. 因此, 如果我们需要保证LRU列表中的热点数据尽量不被刷出, 可以降低`innodb_old_blocks_pct`的值, 并增加`innodb_old_blocks_time`的值

当LRU列表中的页从old列表转到new列表,称之为page made young; 而因为innodb_old_blocks_time的设置导致页没有从old列表转到new列表称之为page not made young

重做日志缓存池独立于缓存池, 用于缓存重做日志信息, 并按一定的频率将其刷新到重做日志中
```shell
show variables like 'innodb_log_buffer_size';
```

在下面三种情况下, 重做日志缓存会刷新到磁盘中:
- Master Thread每一秒刷新重做日志缓存
- 事务提交
- 当重做日志缓冲池剩余空间小于1/2

额外的内存池用于对数据结构本身进行内存缓存, 比如缓存控制对象等

#### checkpoint
checkpoint目的是将缓存池中的脏数据(增删改操作)刷新到磁盘中. 为了避免刷新过程中的数据丢失(比如宕机),一般采用Write Ahead Log策略: 即当事务提交时, 先写重做日志, 再修改页

InnoDB存储引擎内部有两种checkpoint:
- Sharp Checkpoint: 是数据库关闭时所有脏页刷新到磁盘的默认方式,即参数innodb_fast_shutdown=1
- Fuzzy Checkpoint: 只刷新部分脏数据. 发生在如下几种情况
	1. Master Thread Checkpoint
	2. FLUSH_LRU_LIST Checkpoint
	3. Async/Sync Flush Checkpoint
	4. Dirty Page too much Checkpoint

### Master Thread 工作方式
分为InnoDB 1.0.X之前, 1.2.X之前后1.2.X三种情况, 这里不赘述

### InnoDB关键特性
#### 插入缓冲
插入缓冲是InnoDB针对非聚集索引进行插入或更新操作进行的开创性设计.针对这类索引的插入或更新操作, 先判断索引是否在缓冲池内, 是则直接插入, 不是则先放入到Insert Buffer对象中. 这样数据库的这个非聚集索引看似已经插入到叶子节点, 但实际上并没有, 只是存放在另一个位置上. 然后再以一定的频率进行Insert Buffer和辅助索引页子节点的merge操作. 这大大提升了对非聚集索引的插入性能. 其使用时需满足连个条件
- 索引是辅助索引(Secondary Index)
- 索引不是唯一的

#### 两次写
两次写解决的是由于页面失效导致数据刷新到磁盘过程中丢失的情况. 其流程可由下图表示
![innodb-doublewrite](attachment/img/2/innodb-doublewrite.png)

由上图可见,两次写需要两个额外的部分:
- 内存中的两次写缓冲（doublewrite buffer），大小为2MB
- 磁盘上共享表空间中连续的128页，大小也为2MB

其原理是这样的：
1. 当刷新缓冲池脏页时，并不直接写到数据文件中，而是先拷贝至内存中的两次写缓冲区。
2. 接着从两次写缓冲区分两次写入磁盘共享表空间中，每次写入1MB
3. 待第2步完成后，再将两次写缓冲区写入数据文件

这样, 如果数据库在页面写入过程中宕机, 那么在恢复后, 可以从共享表空间中找到该页副本，将其拷贝覆盖原有的数据页，再应用重做日志即可。

两次写的配置参数为`innodb_doublewrite`,默认开启. 

#### 自适应哈希索引
InnoDB存储引擎会监控对象上各索引页的查询, 如果观察到建立哈希索引可由代理性能提升,则建立自适应哈希索引(AHI), 而不是默认的B+数索引.
AHI建立和使用有一个要求:即对索引的访问必须是连续的. 可通过
```shell
show variables like 'innodb_adaptive_hash_index';
```
来查看是否开启(默认是开启的)

#### 异步IO(AIO)
AIO的好处这里不再赘述, 其可以简单的理解为线程执行一个有效的IO操作, 提升IO操作的吞吐量和提升性能. 同时,InnoDB对AIO还做了优化, 可进行IO merge操作(比如在同一个页面中的N次IO操作可以merge为单次IO操作). AIO需要操作系统底层支持libaio库, 可通过
```shell
show variables like 'innodb_use_native_aio';
```
查看AIO是否开启

#### 刷新邻近页
当刷新一个脏页时, InnoDB会检测该页所在区(extent)的所有页面, 如果有脏页, 则一起刷新. 这样做的好处是: 可以通过AIO将多个IO操作进行merge. 可通过
```shell
show variables like 'innodb_flush_neighbor_pages';
```
查看是否开启


### 启动, 关闭和恢复
`innodb_fast_shutdown`参数表示MySQL关闭时InnoDB的行为. 其取值有:
- 0: 完成所有的full merge和merge insert buffer操作, 并将缓存中的脏数据刷新到磁盘中
- 1: 默认值. 不做full merge和merge insert buffer操作, 只将缓存中的脏数据刷新到磁盘中
- 2: 既不做full merge和merge insert buffer操作, 也不将缓存中的脏数据刷新到磁盘中, 只做重做日志工作. 这样在下次mysql启动时, 进行数据恢复

`innodb_force_recovery`参数表示数据恢复的操作. 其取值有:
- 0: 当需要恢复时, 进行所有的恢复操作.当不能恢复时(crash,corruption),将错误写入到错误日志中. 此为默认值

- 1(SRV_FORCE_IGNORE_CORRUPT): 忽略检测到的corrupt页面. **注意: 后续值包含前面的非检测项**
- 2(SRV_FORCE_NO_BACKGROUND): 阻止Master Thread线程运行. 如果Master Thread需要进行full merge操作, 则会导致crash
- 3(SRV_FORCE_NO_TRX_UNDO): 不进行事务回滚操作
- 4(SRV_FORCE_NO_IBUF_MERGE): 不进行插入缓冲(Insert Buffer)的合并操作
- 5(SRV_FORCE_NO_UNDO_LOG_SCAN): 不查看Undo Log, InnoDB会将所有未提交的事务作为以提交
- 6(SRV_FORCE_NO_REDO_LOG): 不进行重做日志操作 
