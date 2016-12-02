## MySQL体系结构和存储引擎

mySQL的启动配置信息可通过
```shell
ps -ef|grep mysqld

# 输出
mysql     4792  4628  0 10:29 ?        00:00:00 /usr/libexec/mysqld --basedir=/usr --datadir=/var/lib/mysql --plugin-dir=/usr/lib64/mysql/plugin --user=mysql --log-error=/var/log/mariadb/mariadb.log --pid-file=/var/run/mariadb/mariadb.pid --socket=/var/lib/mysql/mysql.sock
```
来查看

mySQL的配置文件可通过
```shell
mysql --help|grep my.cnf

# 输出
/etc/mysql/my.cnf /etc/my.cnf ~/.my.cnf 
                      order of preference, my.cnf, $MYSQL_TCP_PORT,
```
来查看, 注意相同的配置, 后面的会覆盖前面的

mysql的体系结构:
![mysql-archetecture](attachment/img/1/mysql-archetecture.png)

组成部分:
- 连接池组件
- 管理服务和工具组件
- SQL接口组件
- 查询分析器组件
- 优化器组件
- 缓冲组件
- 插件式存储引擎(注意: 是基于表而不是数据库)
- 物理文件

### 存储引擎
mySQL的存储引擎是插件式的, 由于MySQL开源, 因此很多大公司都会去定制自己的存储引擎. 比如大名鼎鼎的InnoDB最早就是第三方开发的, 后来被Oracle收购了, 成为OLTP(在线事务处理)应用最广泛的存储引擎. 

#### InnoDB
InnoDB支持事务, 面向OLTP应用. 从mySQL5.5.8版本开始, 成为MySQL默认的存储引擎. 其特点是行锁设计, 支持外键, 并支持类似于Oracle的非锁定读, 即默认读操作不会产生锁. 其默认的隔离级别为REPEATABLE

#### MyISAM
MyISAM不支持事务, 表锁设计, 但支持全文索引, 主要用于OLAP(在线分析处理)应用. 其另一个与众不同的地方在于他的缓冲池只缓存索引文件,而不缓存数据文件. 这和大多数的数据库都不同. MyISAM是5.5.8之前默认的存储引擎

MyISAM存储引擎文件由MYI和MYD组成. 其中MYI是存储索引文件, MYD是存储数据文件

#### NDB
NDB存储引擎是一个集群存储引擎, 类似于Oracle RAC(Real Application Cluster). 但和Oracle RAC sharing everything不一样, NDB是sharing nothing. 其特点是, 数据全部放入缓存中(从5.1版本开始, 非索引数据也可放入磁盘中), 因此查询速度极快

#### Memory
Memory存储引擎会将数据全部放入缓存中, 因此数据库重启或崩溃, 数据会全部丢失. 其非常适合存放临时表的数据. Memory存储引擎默认使用Hash索引,而不是我们熟悉的B+树索引

memory存储引擎在使用上有些限制, 比如只支持表锁, 并发性能差. 不支持TEXT和BLOB类型数据. 另外, 变长字段VARCHAR是安装定长字段CHAR的方式存储的,这样会浪费内存. 

还有点需要注意: MySQL使用memory存储引擎存放查询的中间结果. 如果中间结果大于memory引擎的缓存设置, 或者中间结果中有TEXT或BLOB字段, 则MySQL会将中间结果放入MyISAM存储引擎中(之前提到MyISAM不缓存数据), 因此对查询的性能有影响. 

#### Archive
Archive存储引擎只支持INSERT和SELECT操作. 其用于对数据进行压缩归档操作. 

#### Federated
Federated存储引擎并不存放数据, 只是指向一台远程的MySQL数据库服务器上的表. 类似于SQL Server的链接服务器和Oracle的透明网关. 不同的是, Federated存储引擎只支持MySQL数据库表, 不支持其他异构数据库表

#### Maria
Maria存储引擎用于取代MyISAM存储引擎, 成为MySQL的默认存储引擎. 其特点是:支持缓存数据和索引文件, 行锁设计,提供MVCC(多版本并发控制), 支持事务和非事务选项, 以及更好的BLOB处理性能

![storage-engine-compare](attachment/img/1/storage-engine-compare.png)
 
可以通过`show engines`或查看`information_schema`数据库的`engines`表来查看MySQL支持的存储引擎

### 连接方式

#### TCP/IP
TCP/IP是网络中连接MySQL最多的一种方式
```shell
mysql -u<userName> -p<password> -h<hostIP> -P<port>
```

#### 命名管道和共享内存
命名管道和共享内存只能用在同一台机器上. 命名管道要求MySQL配置文件需要启用`--enable-named-pipe`选项; 共享内容要求MySQL配置文件启用`--shared-memory`选项, 并且客户端还需启用`--protocol=memory`选项

#### Unix域套接字
这个在Unix或Linux环境中使用, 并且要求client和server在一台服务器上. server配置需要启用`--socket=<mysql.sock路径>`.

mysql.sock路径可通过`show variables like 'socket'`来获取到

使用方式如下:
```shell
mysql -u<userName> -p<password> -S /var/lib/mysql/mysql.sock
```


