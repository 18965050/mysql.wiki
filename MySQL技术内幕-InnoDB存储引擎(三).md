## 文件

### 参数文件
MySQL的参数文件及加载顺序可以通过`mysql --help|grep my.cnf`来获知

MySQL的参数其实就是一个键值对, 可在配置文件中配置, 可通过`show variables`命令查看,也可以查下`information_schema.global_varialbes`表. 比如查看`innodb_buffer_pool_size`可执行sql语句
```sql
select * from information_schema.GLOBAL_VARIABLES a where a.VARIABLE_NAME like 'INNODB_BUFFER_POOL_SIZE';
```

MySQL的参数类型分为
- 动态参数: 在实例的生命周期内可以修改. 
	MySQL提供了set命令可用于修改会话或全局的参数值.格式为
	```sql
	set [global|session] system_var=expr 
	set [@@global.|@@session.|@@]system_var=expr
	```

	注意,即使修改的是全局环境的变量, MySQL重启后还是从配置文件中读取参数, 而不是修改值

	注: @@表示系统变量, @表示用户变量
	要想设置一个用户变量, 可以
	```sql
	set @var=value		# 在set中使用=而不是:=
	select @a:=1;		# 在select中使用:=而不是=
	```

- 静态参数: 在实例的生命周期内不能修改

### 日志文件
####　错误日志
可通过
```sql
show variables like 'log_error';
```
来定位错误日志文件的位置. 当mysql运行错误时, 应该首先查看错误日志文件

#### 慢查询日志
默认情况下, MySQL不启动慢查询日志. 可通过
```sql
show variables like 'slow_query_log'; # 或
show variables like 'log_slow_queries'; #此参数已废弃
```
来查看是否启动. 通过`set`命令进行设置
另外, 可通过`long_query_time`参数来设置慢查询的阈值(默认10s)

还有个参数`log_queries_not_using_indexes`, 用于记录是否有不走索引的查询. 在MySQL5.6.5版本中,新增了个`log_throttle_queries_not_using_indexes`参数, 表示每分钟运行记录到slow log的且未使用索引的SQL语句次数. 此参数默认为0, 表示不限制

MySQL的`mysqldumpslow`命令可用于分析slow log文件

慢查询日志既可以记录在文件中, 也可以记录在表(mysql.slow_log)中, 这是通过
```sql
show variables like 'log_output'; 
```
是否为`FILE`还是`TABLE`来判断的.`slow_log`表默认的存储引擎为CSV存储引擎, 这对大数据量的查询效率不高, 可以转换为MyISAM存储引擎.修改`slow_log`表的存储引擎需要先关闭慢查询
```sql
set global slow_query_log=off;
alter table mysql.slow_log engine-MyISAM;
set global slow_query_log=on; 
```

InnoSQL版本(这个是网易的MySQL定制版本)加强了对应SQL语句的捕获方式. 在原版MySQL的基础上在slow log中添加了对于逻辑读取(logical reads)和物理读取(physical reads)的统计. 物理读取指的是从磁盘镜像IO读取的次数, 逻辑读取指的是包含所有的读取, 不管是磁盘还是缓冲池.用于可以通过额外的参数`long_query_io`将超过指定逻辑IO次数的SQL语句记录到slow log中.该值默认为100.为了兼容原MySQL数据库的运行方式, 还添加了`slow_query_type`参数. 用于表示启用slow log的方式. 可选值:
- 0: 不将SQL语句记录到slow log
- 1: 根据运行时间将SQL语句记录到slow log
- 2: 根据逻辑IO次数将SQL语句记录到slow log
- 3: 根据运行时间和逻辑IO次数将SQL语句记录到slow log

#### 二进制文件(bin log)
二进制文件记录对MySQL执行更改的所有操作,但不包括select和show这类操作. 其主要作用在于:
- 恢复(recovery): 某些数据的恢复需要二进制日志.比如一个数据库全备文件恢复后, 用户可以通过二进制日志进行point-in-time的恢复
- 复制(replication): 通过复制和执行二进制日志使一台远程的MySQL数据库(slave)和另一台MySQL数据库(master)进行实时同步
- 审计: 用户可以通过二进制日志中的信息来进行审计, 判断是否有遭受攻击的行为. 

可以通过
```sql
show variables like 'log_bin%';
```
来判断二进制文件是否启动(默认不启用). 如果启用后, 二进制文件的默认命名规则为主机名+序列号, 存放在`datadir`目录下

影响bin-log的参数有:
- max_binlog_size: 单个日志文件最大值. 默认1G
- binlog_cache_size: 当使用事务的表存储引擎(比如InnoDB),所有未提交的二进制日志会被记录到一个缓存中去. 等该事务提交时直接将缓存中的二进制日志写入二进制文件. 此缓存大小由binlog_cache_size决定. 默认为32k, **需要注意的是此值针对的是会话而不是全局**,因此不能设置太大.
- sync_binlog: 为1时表示每次写操作均同步写入磁盘,不使用binlog_cache,binlog_cache_size设置无效; 为0时表示使用binlog_cache
- binlog_do_db,binlog_ignore_db: 表示需要写入或忽略写入哪些库的日志. 默认为空,表示需要同步所有库的日志到二进制日志
- log-slave-update: 为OFF表示如果当前数据库为slave, 则不会将从master取得并执行的binlog写入自己的binlog中去. ON表示写入; 如果需要搭建master-->slave-->slave环境,则此参数必须设置为ON
- binlog_format: 
	- STATEMENT: binlog记录的是逻辑Sql
	- ROW: 记录表的行更改情况,ROW格式数据记录会比较大, 但并发性会比较好
	- MIXED: 结合STATEMENT和ROW. 在如下的情况下回使用ROW格式: 表的存储引擎为NDB; 使用了UUID(),USER(),CURRENT_USER(),FOUND_ROWS(),ROW_COUNT()等; 使用了INSERT DELAY语句;使用了用户定义函数;使用临时表

#### 套接字文件
此文件是给Unix域套接字方式连接使用的. 可通过
```sql
show variables like 'socket';
```
来查看位置

#### pid文件
存储MySQL实例的进程号. 可通过
```sql
show variables like 'pid_file';
```

#### 表结构定义文件
存储引擎是对表生效的. 因此不管MySQL使用何种存储引擎,每个表都有一个以`.frm`结尾的文件,用来定义表的结构

#### InnoDB存储引擎文件
##### 表空间文件
InnoDB采用将存储的数据按表空间(tablespace)进行存放的设计. 默认配置下会有个初始大小的10MB,名称为ibdata1的文件.可通过参数`innodb_data_file_path`对其进行查看和修改
```shell
show variables like 'innodb_data_file_path';

[mysqld]
innodb_data_file_path=<path1>:<spec>[;<path1>:<spec>]
```

默认情况下,所有基于InnoDB的表数据都会记录到此共享表空间中. 也可以通过设置`innodb_file_per_table`,使每个表产生一个独立的表空间文件, 命名规则为`表名.ibd`. 需要注意的是: 即时每个表一个表空间文件,这些表空间文件也仅存储表的数据, 索引和Insert Buffer等信息.其余信息还是放在共享表空间中. 

##### 重做日志文件
重做日志文件对于系统故障重启后的数据恢复起到至关重要的作用. 每个InnoDB存储引擎至少有一个重做日志组(group), 每个文件组下至少有2个重做日志文件, 比如默认的ib_logfile0和ib_logfile1.日志重做以rollover的方式进行. 其配置参数有:
- innodb_log_file_size: 每个重做日志大小
- innodb_log_files_in_group: 每个分组中重做日志个数
- innodb_mirrored_log_gruops: 有多少个日志分组
- innodb_log_group_home_dir:重做日志路径. 默认为`./`,表示在MySQL datadir路径下 

重做日志和binlog的区别:

1. binlog记录的是于MySQL数据库相关的日志, 包括InnoDB,MyISAM, Heap等其他存储引擎的日志. 而InnoDB重做日志只记录该存储引擎自身的事务日志

2. 记录的内容不同. binlog记录的是事务的具体内容,为逻辑日志. 而InnoDB重做日志记录的是每个页更改的物理日志

3. 记录的时间不一样.binlog在事务提交前进行记录, 只写磁盘一次.不管此时事务有多大.而在事务进行过程中, 却不断有重做日志条目被写入重做日志文件中

重做日志条件的结构为:
![redo-log-item-structure](attachment/img/3/redo-log-item-structure.png)

如前所述,重做日志并不是直接写入日志文件中, 而是先缓存到重做日志缓存中, 在一定的条件下(比如Master Thread每秒,`innodb_flush_log_at_trx_commit`参数配置)刷新到磁盘中的重做日志中.