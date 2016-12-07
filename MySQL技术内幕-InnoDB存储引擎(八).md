## 备份和恢复

### 分类
根据备份方法, 可分为:
- Hot Backup(热备份): 对正在运行的数据库操作没有任何影响,又称Online Backup
- Cold Backup(冷备份): 停止数据库的情况下进行, 最简单, 只需要复制相关数据库的物理文件
- Warm Backup(温备份): 在运行的数据库下操作, 但会有所影响, 比如加一个全局读锁以保证备份数据的一致性

根据备份文件, 可分为:
- 逻辑备份: 指的是备份的文件是可读的. 比如sql语句
- 裸备份: 通过工具(ibbackkup,xtrabackup等)复制物理文件

根据备份内容, 可分为:
- 完全备份
- 增量备份
- 日志备份

### 逻辑备份
#### mysqldump
mysqldump用于完成转存数据库的备份及不同数据库之间的移植.语法如下:
```sql
mysqldump [argument] > filename
```
比如
```sql
mysqldump --all-databases >dump.sql
mysqldump --database db1 db2 >dump.sql
```

mysqldump一些重要参数说明:
- `--single-transaction`: 在备份开始前, 先执行START TRANSACTION命令,以此来获得备份的一致性.
- `--lock-tables(-l)`: 备份时,依次锁住每个架构下所有表, 一般用于MyISAM存储引擎.当备份时, 只能对数据库进行读操作.对于InnoDB存储引擎, 不需要使用此参数,`--single-transaction`即可.
- `--lock-all-tables(-x)`: 备份过程中, 锁住所有架构的所有表.
- `--add-drop-database`: 在CREATE DATABASES前先运行DROP DATABASE,此参数需要和`--all-databases`或者`--databases`一起使用
- `--master-data[=value]`:该参数产生的备份转存文件主要用来建立一个replication. 当value=1时, 转存文件记录CHANGE MASTER语句;value=2时,CHANGE MASTER被写出注释.默认value为空. 此参数会自动忽略`--lock-tables`选项, 并自动添加`--single-transaction`选项
- `--events(-E)`:备份事件调度器
- `--routines(-R)`: 备份存储过程和函数
- `--triggers`:备份触发器
- `--hex-blob`:将BINARY,VARBINARY,BLOB和BIT类类型备份为十六进制的格式
- `--tab=path(-T path)`: 产生TAB分割的数据文件.
- `--where='where_condition'(-w 'where_condition')`:where条件

#### SELECT ... INFO OUTFILE
```sql
SELECT [column 1],[column 2]...
INTO
OUTFILE 'file_name'
[{FIELDS|COLUMNS}
{TERMINATED BY 'string'}]
[[OPTIONALLY] ENCLOSED BY 'char']
[ESCAPED BY 'char']
]
[LINES
[STARTING BY 'string']
[TERMINATED BY 'string']
]
FROM TABLE WHERE ...
```

### 逻辑备份恢复
```sql
mysql -u<userName> -p<password> <dump.sql
```
或者可以
```sql
LOAD DATA INTO TABLE <tableName> IGNORE 1 LINES INFILE 'fileName';
```

或者使用mysqlimport

### 二进制文件的备份和恢复
MySQL默认不启动binlog,要启动, 可配置如下参数
```sql
[mysqld]
log-bin=<path>
sync-binlog=1
innodb_support_xa=1
```

另外, 可通过mysqlbinlog来恢复binlog

### 热备份
ibbackup工具,xtrabackup工具

### 复制
