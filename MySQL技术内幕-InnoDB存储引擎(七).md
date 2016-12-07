## 事务
事务的4个特性: ACID

事务的类型:
- 扁平事务: 事务是串行的, 且事务中没有保存点(SAVEPOINT), 要么全部提交, 要么全部回滚
- 带有保存点的扁平事务: 可提交或回滚到某个保存点
- 链事务: 是带有保存点的扁平事务的一个变种. 前一个事务结束会隐式的将必要的上下文传递给下一个事务开始
- 嵌套事务: 事务可以类似于树形结构,一个事务中可以嵌套另一个事务
- 分布式事务: 针对多个数据源的情况

InnoDB支持上述除嵌套事务外的所有事务类型.嵌套事务可通过保存点来模拟串行的嵌套事务

### 事务实现
事务的原子性, 一致性和永久性是通过redo log和undo log来实现的. redo log实现原子性和持久性, undo log实现一致性. 
redo log实现恢复提交事务修改的页操作,undo log则回滚事务到某个特定的版本. redo log记录的是物理日志, 即页的物理修改操作, undo log记录的是逻辑日志,即对每行记录(ROW)进行记录

#### redo log
redo log用来实现事务的一致性. 一般情况下, 当事务提交时, InnoDB会继续fsync系统调用, 强制将日志从redo log缓存刷新到磁盘中. 但也有个参数`innodb_flush_log_at_trx_commit`用来控制redo log的刷新策略:
- 0: 事务提交时不进行redo log操作, 由Master Thread每秒钟进行redo log的fsync调用
- 1: 默认值, 每个事务提交都调用fsync, 进行磁盘刷新
- 2: 事务提交时进行redo log操作, 但日志仅写入缓存,不fsync到磁盘.这种情况下, 若MySQL宕机而系统不宕机, 不会导致事务的丢失. 但若系统宕机,重启数据库后会存在事务丢失的情况. 

#### redo log和binlog的区别(之前已说过)
- redo log是InnoDB存储引擎层面的, 不是所有的存储引擎都有redo log,而binlog是MySQL数据库层面的, 任何存储引擎对数据库的修改都会记录binlog
- binlog是逻辑日志, 对应的是SQL语句.redo log是物理日志, 记录的是页的修改
- 两种日志写入磁盘的时间点不同. binlog只在事务完成时一次性写入; redo log在事务过程中不断的写入(我理解应该是写入redo log缓存中),因此日志并不是随事务的提交顺序写入的

#### redo log 块(block)
在InnoDB存储引擎中, redo log无论在缓存中,还是磁盘中都是以512字节的块来进行存储的. 日志块除了日志本身外, 还包括日志头(12个字节)和日志尾(8个字节), 因此每个块能存储日志的实际大小为492个字节
![redo-log-block](attachment/img/7/redo-log-block.png)

#### 刷新策略
- 事务提交时(innodb_flush_log_at_trx_commit设置为1)
- log buffer中有一半的内存空间已被使用
- log checkpoint 时

#### 重做日志格式
重做日志的页数据格式为:
![redo-log-page-structure](attachment/img/7/redo-log-page-structure.png)

#### undo log
undo log用于事务的回滚. 和redo log不同, undo log放在一个特殊的段(回滚段 rollback segment)中.如果rollback段最多可记录1024个undo log segment,也就是1024个并发事务
undo log在事务回滚时实际上做了相反的动作, 比如对应insert操作回滚时执行delete, delete操作回滚时执行insert, update操作则update相反的操作. undo log还有另一个作用,用于MVCC(多版本并发控制),即当用户读取一行记录时, 若该记录已经被其他事务占用,当前事务可以通过undo读取之前的行版本信息,以此来实现非锁定读. 

undo log的参数有:
- innodb_undo_directory: 用于设置rollback segment文件所在的路径. 默认为'.',表示存放在InnoDB的数据目录下
- innodb_undo_logs:在InnoDB1.2版本前,此参数为innodb_rollback_segments: 回滚段是数量. 默认128. 这样,支持的并发事务数为1024*128.
- innodb_undo_tablespaces: 设置用来构成回滚段文件的数量. 当此值大于1时, 回滚段会比较均匀的分布在多个文件中. 

需要注意的一点是: 并不是每个事务申请一个单位的undo页面,因为这样对资源的浪费非常的严重.一般来说, 如果一个undo页面使用空间容量小于3/4, 表明此页面可以重用

#### purge
对于delete和update操作, 并不是直接将数据删除或修改, 因为存在着事务的滚回和MVCC等,而是先做一个标记, 等需要最终删除的是进行purge操作. 

影响purge的参数有:
- innodb_purge_batch_size: 一次purge的undo页面数(注意一个undo页可能包含多个事务)
- innodb_purge_threads: purge的线程数
- innodb_max_purge_lag: 控制history list的长度(这个用于当InnoDB存储引擎压力很大而每次purge不是很给力时, history list就会变得很长).默认为0, 表示不限制. 如果有限制值, 则当history list长度大于此值时, 会延迟DML(增删改)的操作

#### group commit
为了提高fsync的使用效率, 当前数据库均提高了group commit的功能, 即一次commit能保证多个事务被写入日志中. 对于InnoDB来说, 是通过两阶段操作来实现的:
- 修改内存中对应的事务信息, 并将日志写入重做日志缓存
- 调用fsync, 确保日志从缓存中写入到磁盘中. 

但对于InnoDB1.2之前的版本, 在开启binlog的情况下, group commit会实效. 这个问题在MySQL5.6的版本中被解决了, 通过一种叫GLGC(Binary Log Group Commit)的技术

### 事务控制语句
MySQL的默认事务设置是自动提交(autocommit=1), 可通过将此值设置为0来手动的进行事务操作.
影响事务的语句有:
- BEGIN/START TRANSACTION: 显示的开启一个事务. 在MySQL存储过程中, 由于BEGIN和END搭配, 只能使用START TRANSACTION
- COMMIT/COMMIT WORK: 事务提交. 两者的区别在于COMMIT WORK可以控制事务结束后的行为是CHAIN还是RELEASE.可通过参数`completion_type`不同的设置来查看两者的区别. 当`completion_type`为:
	- 0: 默认值, COMMIT和COMMIT WORK等价
	- 1: CHAIN.COMMIT WORK等价于COMMIT AND CHAIN, 表示自动开启一个相同隔离级别的另一个事务
	- 2: RELEASE. COMMIT WORK等价于COMMIT AND RELEASE, 表示事务结束后自动断开和server的连接
- ROLLBACK/ROLLBACK WORK: 事务回滚
- SAVEPOINT identifier: 创建保存点, 一个事务可有多个SAVEPOINT
- ROLLBACK TO [SAVEPOINT] identifier: 将事务回滚到某个保存点
- SET TRANSACTION: 设置事务的隔离级别. 可以为: READ UNCOMMITED, READ COMMITED, REPEATABLE READ, SERIALIZABLE

### 隐式提交的SQL语句
- DDL语句
- 用来隐式修改MySQL架构的操作, 比如CREATE/DROP/RENAME USER, GRANT/INVOKE, SET PASSWORD等
- 管理语句: ANALYZE TABLE, CACHE INDEX, CHECK TABLE, LOAD INDEX INTO CACHE, OPTIMIZE TABLE, REPAIR TABLE等

### 事务的统计
对于显示的事务,可通过:
```sql
show global status like 'com_commit';
show global status like 'com_rollback';
```
来进行统计. 需要注意的是, 这两个值不包含隐式的事务

### 事务的隔离级别
MySQL的事务隔离级别和SQL标准定义的完全相同, 为:
- READ UNCOMMITED
- READ COMMITED
- REPEATABLE READ
- SERIALIZABLE

MySQL默认的隔离级别为REPEATABLE READ, 这和Oracle或SQL Server的不同. 其再此级别上, 通过next-key lock技术, 实际上可以达到SERIALIZABLE的隔离级别

修改全局或会话的隔离级别语句为:
```sql
SET [GLOBAL|SESSION] TRANSACTION ISOLATION LEVEL
READ UNCOMMITED | READ COMMITED| REPEATABLE READ| SERIALIZABLE
```

如果要在配置文件中修改, 则为:
```sql
[mysqld]
transaction-isolation=READ-COMMITED
```

### 分布式事务
InnoDB对于分布式事务要求事务的隔离级别为SERIALIZABLE

分布式事务的组成部分包括
- 一个或多个资源管理器(Resource Manager). 比如MySQL, Oracle数据库实例等
- 一个事务管理器(Transaction Manager): 协调参与全局事务中的各个事务
- 应用程序: 定义事务的边界, 指定全局的事务操作

![xa-model](attachment/img/7/xa-model.png)

还有一种分布式事务存在于MySQL的各个存储引擎之间,称之为内部事务. 这里不再赘述

### 事务使用注意
- 不要在循环中提交事务
- 不要自动提交事务
- 不要通过HANDLER来自动回滚事务,这样可能不会发现问题
- 执行时间过长的事务可以进行批次事务提交