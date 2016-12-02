## 锁

### Lock和Latch的区别
![lock_latch_compare](attachment/img/6/lock_latch_compare.png)

### InnoDB存储引擎中的锁
InnoDB中的锁分为两类:
- 共享锁(S Lock)
- 排他锁(X Lock)

![slock-xlock](attachment/img/6/slock-xlock.png)

此外, InnoDB支持多粒度锁定, 这种锁定允许事务在行级上的锁和表级上的锁同时存在. 为了支持这种在不同粒度上对象的加锁,InnoDB支持一种额外的锁方式, 称为意向锁(Intention Lock)

当加了意向锁之后, InnoDB中锁的兼容性为:
![lock-with-intention](attachment/img/6/lock-with-intention.png)

对于事务中锁使用的情况, 可以查看`information_schema.innodb_trx`,`information_schema.innodb_locks`,`information_schema.innodb_lock_waits`这三张表的信息

#### 一致性非锁定读
一致性非锁定读是InnoDB通过行多版本控制的方式来读取当前执行时间数据库中的行的数据, 其不需要等待此行上X锁的释放. 由于其读取的快照数据为undo段中的回滚数据, 因此不存在额外快照数据的开销. 并且, 这种方式是不需要加锁的, 因为快照数据不存在修改的情况. 

这种非锁定读机制极大的提升了数据库的并发性. 在InnoDB引擎默认设置下, 这是默认的读机制(即不需要任何锁).但需要注意的是, 在InnoDB不同的事务级别, 读取的方式不一样,并不是每个事务级别均采用一致性非锁定读这种方式. 即使采用, 不同的事务级别对于快照的定义也不相同. 

这种方式有个专有名词定义, 称之为MVCC(多版本并发控制技术)

- READ COMMITED: 采用一致性非锁定读,读取的是最新的快照数据
- REPEATABLE READ: 采用一致性非锁定读,读取的是最初的快照数据


#### 一致性锁定读
根据上面的说明,InnoDB默认的事务级别为REPEATABLE READ,默认的读取方式为一致性非锁定读. 但在有些情况下, 我们可以对读取操作加锁. 发生在:
- SELECT ... FROM UPDATE: 加X锁, 此时不允许对读取数据加任何锁
- SELECT ... LOCK IN SHARE MODE: 加S锁. 可加S锁, 但不能加X锁

#### 自增长与锁
自增长列的锁是一种特殊的锁, 称之为Auto-Inc Lock. 在MySQL5.1.22版本前, 其实现方式并不是再等事务结束后才释放锁, 而是在自增长值插入后就释放锁(为了提升性能); 在MySQL5.1.22版本后, 其又进一步进行了优化, 采用一种轻量级互斥量的自增长实现机制. 影响自增长锁的参数为`innodb_autoinc_lock_mode`, 其含义说明如下:
![autolock-inc-mode](attachment/img/6/autolock-inc-mode.png)

另外,需要注意的是在InnoDB存储引擎中, 自增长列必须是索引, 且必须是索引中的第一个列; 第二点在MyISAM存储引擎中不要求

#### 外键和锁
外键主要用于引用完整性的约束检查. 在InnoDB存储引擎中, 对于一个外键列, 如果没有显示的加索引,InnoDB会自动给其添加一个索引. 

对于外键值的更新或插入,首先需要查询父表中的记录.需要注意的是, 此时对于父表的select操作, 不是使用一致性非锁定读的方式,而是采用`SELECT... LOCK IN SHARE MODE`添加共享锁的方式.这是由于一致性非锁定读读取的是快照数据, 而父表数据本身可能已经发生了变化, 因此一定需要加锁

### 锁的算法
#### 行锁的三种算法
InnoDB存储引擎有三种行锁算法, 分别为:
- record lock: 单个记录上的锁
- gap lock: 间隙锁, 锁定一个范围, 但不包括记录本身
- next-key lock: record lock+gap lock.即锁定一个范围, 并锁定记录本身

record lock总是会去锁住索引记录, 如果InnoDB存储引擎表在建立时没有设置任何索引, InnoDB会使用隐式的主键进行锁定

InnoDB对于行的查询都采用的是next-key lock这种锁定方式. 比如一个索引有10,11,13,20四个值,那么该索引可能被next-key lock的区间为:
```
(-∞, 10]
(10, 11]
(11, 13]
(13, +∞]
```
此时查询索引为12的数据,就会将`(11, 13]`这个范围进行锁定

需要注意的是, 如果查询的索引含有唯一属性, InnoDB会对next-key lock进行优化, 使其降级为record lock

另外, 可以通过下面两种方式显试的关闭gap lock:
- 事务级别设置为READ COMMITED
- 设置参数`innodb_locks_unsafe_for_binlog=ON`

#### 幻读问题(phantom problem)
幻读指的是在同一个事务下, 连续执行两次相同的sql语句可能导致不同的结果(注意, 这是MySQL的解释,类似于下面的不可重复读).让我们举个例子来说明下:
![phantom-problem](attachment/img/6/phantom-problem.png)

上述例子中, 会话A的`SELECT ...FOR UPDATE`语句会加X锁, 由于事务级别已经修改为READ COMMITED级别了, 因此使用的是record lock, 在会话B中插入值为4,其并不对单条记录修改, 因此可以插入成功. 再回到会话A, 此时再执行相同的sql发现数据就会多出一条, 这个就是幻读问题. 

幻读问题在Oracle数据库需要将事务级别设置为SERIALIABLE才能防止, 但在MySQL InnDB存储引擎上, 事务级别为REPEATABLE READ就可以防止. 这是由于在此事务级别上, 锁的方式为next_key lock,其对会话A中(2,+∞)范围内的记录加锁, 这样防止了会话B在A事务未提交时进行的插入操作. 

### 锁解决的问题
- 脏读: 首先需要理解脏读和脏页的区别. 脏页是正常的情况,指的是修改的数据保存在缓存页中, 还没有刷新到磁盘中. 脏读指的是一个事务可以读取到另一个事务中未提交的数据. 脏读情况子在现在主流的数据库中并不容易出现, 这是由于主流的数据库,比如Oracle,SQL Server默认的事务隔离级别为READ COMMITED, MySQL则为REPEATABLE READ
- 不可重复读: 指的是两个事务对相同的数据集进行操作. 当一个事务在另一个事务未提交时, 对数据集做了修改, 导致另一个事务两次读取的内容不一致. 不可重复读和脏读的区别在于脏读是读取到未提交的数据,而不可重复读是读取到已提交的数据. 
- 丢失更新: 即一个事务的更新操作会被另一个事务所覆盖

### 阻塞
锁的加入使得对相同资源的访问再获取不到锁的情况下需要阻塞.有两个参数来控制阻塞的行为:
- `innodb_lock_wait_timeout`: 阻塞等待超时时间,默认50秒
- `innodb_rollback_on_timeout`:阻塞超时事务是否回滚. 默认OFF,表示不回滚, 这个需要特别注意

### 死锁
死锁指的是两个或量以上的事务执行过程中, 因争夺锁资源而造成一种相互等待的现象

### 锁升级
锁升级指的是降低当前锁的粒度, 比如讲行锁转换为页锁或表锁.InnoDB存储引擎不存在锁升级的情况, 因为其不是根据每个记录来产生行锁的,而是对事务访问的每个页对锁进行管理. 