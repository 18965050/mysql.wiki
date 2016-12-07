## 表
在InnoDB存储引擎中, 表是根据主键顺序组织存放的, 这种存储方式的表称为索引组织表. 在InnoDB存储引擎中, 每张表都有主键(PK). 如果没有定义PK,则按如下规则创建
- 是否存在非空的唯一索引, 如果有, 该列即为PK
- 不符合上述条件, InnoDB存储引擎自动创建一个6字节大小的指针.

可通过`_rowid`中数据来判断哪个字段为主键. 但需要注意的是`_rowid`只能查看PK为单字段的情况, 对应PK为多字段组成就不行了

### InnoDB逻辑存储结构
InnoDB逻辑存储结构类似于Oracle的存储结构: 数据被放在表空间(tablespace)中. 表空间由段(segment), 区(extent)和页(page)组成. 页在一些文档中又称为块(block). 如图所示:
![innodb-storage-structure](attachment/img/4/innodb-storage-structure.png)

#### 表空间
InnoDB的表空间可以是共享的表空间,也可以通过设置`innodb_file_per_table=ON`使每张表独立的表空间.但即便是每张表独立的表空间, 也只会存放数据, 索引和插入缓存页. 其他的数据, 比如undo信息,系统事务信息,二次写缓冲等等还是放在共享表空间中 

#### 段
常见的段有数据段, 索引段和回滚段.前面已经介绍InnoDB存储引擎表是索引组织的,因此数据即索引,索引及数据.数据段为B+树的叶子节点,索引段为B+树的非索引节点

#### 区
区由连续的页面组成,在任何情况下每个区的大小都为1M.为保证区中页的连续性, InnoDB存储引擎异常从磁盘申请4~5个区. 默认情况下, InnoDB存储引擎页的大小为16K(可通过`innodb_page_size`参数查看),这样一个区有64个连续的页.

在用户启用`innodb_file_per_table`, 让每个表一个表空间时, 会先使用32个页大小的碎片页来存放数据,使用完后才进行64个连续页(一个区)的申请, 这样对小表或是undo段可节省磁盘空间

#### 页
页也被称为块(block),默认为16K.也可以通过`innodb_page_size`参数来进行修改.InnoDB存储引擎的常见页类型有:
- 数据页
- undo页
- 系统页
- 事务数据页
- 插入缓冲位图页
- 插入缓冲空闲列表页
- 未压缩的二进制大对象页
- 压缩的二进制大对象页

InnoDB存储引擎是面向行的, 最多可以存放7992(16K/2-200)条记录

### InnoDB行记录格式
在InnoDB1.0.X之前的版本中, 提供了Cmpact和Redundant两种格式来记录数据. Redundant格式是为了兼容之前的版本而保留的. 目前默认的记录格式为Compact格式.可通过
```sql
show table status like <tableName>\G;
```
返回信息中的Row_format来查看

#### Compact记录格式
![innodb-row-compact-structure](attachment/img/4/innodb-row-compact-structure.png)

说明参见P116

#### Redundant记录格式
![innodb-row-redundant-structure](attachment/img/4/innodb-row-redundant-structure.png)

说明参见P120

#### 行溢出数据
一条记录中的大字段,比如BLOB, TEXT等字段会被放在数据页面之外. 另外, 即使是VARCHAR类型数据, 已让可能被放在溢出行上. 
MySQL的VARCHAR最大长度可到65535, 单位为字节(指的是最大的长度单位为字节, 但VARCHAR本身支持的是字符类型. 这个需要特别注意), 但排除其他开销后, 能放的最大长度为65532. 且这个长度指的是一行中所有VARCHAR字段长度的总和.也就是说, 如果一张表有3个VARCHAR(22000)字段,在`sql_mode`为严格模式下是不能创建成功的. 另外,考虑下, 数据页默认大小是16K,怎么能存下65532个字节? 这时候数据会存放在Uncompress BLOB页中.而数据页只保存768个字节

#### Compressed和Dynamic行记录格式
之前InnoDB1.0.x版本的行记录格式(Compact,Redundant)称为Antelope格式, 新的记录格式称为Barracuda格式,包含Compressed和Dynamic格式.
新的记录格式采用完全行溢出方式: 数据页中只存放20个字节的指针, 实际的数据存放在OffPage中, 而之前的Compact和Redundant两种格式会存放768个前缀字节.

Compressed行记录格式另一个功能是行数据会以zlib算法进行压缩

#### CHAR的存储
按照惯常的理解, CHAR存放的是固定长度的字符.需要注意的是,CHAR不同于VARCHAR,其存放的是字符,而不是字节. **因此对于多字节的字符编码,CHAR类型不再代码固定长度的字符串,而是可变字符类型了.对于未能占满长度的字符还是填充0x20. 也就是说, 在多字节字符集的情况下,CHAR和VARCHAR实际存储是没有区别的**

### InnoDB数据页结构
![innodb-page-structure](attachment/img/4/innodb-page-structure.png)

说明见P133

### 页面File Fomat命名
根据之前说的, 老的File Format为Antelope, 新的File Fomat为Barracuda. 可通过
```sql
show variables like 'innodb_file_format';
```
来查看当前File Fomat

如果设置了`innodb_file_format_check=ON`(默认设置), 则如果出现不支持的文件格式, 错误日志中会报错

### 约束
#### 完整性约束
InnoDB提供的完整性约束包括
- PK约束
- Unique约束
- FK约束
- Default约束

约束既可以在表创建时同时创建, 也可以通过alter table来实现

约束信息被保存在`information_schema.table_constraints`表中

#### sql_mode
对一张表建立约束后, 如果没有设置`sql_mode`为严格模式, 非法数据也能够插入到表中,只是会多条warning. 比如:
```sql
create table a (id int not null, date date not null);

insert into a select null, '2016-11-30';

show warnings;
```
数据可以被插入到表中, 但如果设置了`sql_mode`为严格模式(`sql_mode=STRICT_TRANS_TABLES`),非法数据则插入不了

#### ENUM约束
MySQL没有check约束. 但可以通过ENUM来实现简单的Check约束
```sql
create table a(
	id INT,
	sex ENUM('male','female'));

insert into a select 1, 'femail';
insert into a select 2, 'bb';
);
```
上述第二条插入语句在`sql_mode`为严格模式下插入不成功

#### Trigger约束
其他复杂的约束可通过Trigger约束来实现.Trigger创建格式为:
```sql
CREATE 
[DEFINER={USER|CURRENT_USER}]
TRIGGER trigger_name BEFORE|AFTER INSERT|UPDATE|DELTE
ON tbl_name FOR EACH ROW 
trigger_stmt
```

一张表最多只能创建6个触发器,且触发器是对每条记录(ROW)生效

#### FK约束
InnoDB是完全支持外键约束的, 不像MyISAM不支持(其对外键只是起到注释的作用).
```sql
[CONSTRAINT] [symbol] FOREIGN KEY
[index_name] (index_col_name,...)
REFERENCES tbl_name (index_col_name,...)
[ON DELETE reference_option]
[ON UPDATE reference_option]

reference_option:
RESTRICT|CASCADE|SET NULL|NO ACTION	#NO_ACTION和RESTRICT功能是相同的
```

InnoDB存储引擎会自动的给FK添加索引

### 视图
视图即为虚表,由SQL查询来定义.
```sql
CREATE
[OR REPLACE]
[ALGORITHM={UNDEFINED|MERGE|TEMPTABLE}]
[DEFINER={user|current_user}]
[SQL SECURITY {DEFINER|INVOKER}]
VIEW view_name [(column_list)]
AS select_statement
[WITH [CASCADE|LOCAL] CHECK OPTION]
```

`WITH CHECK OPTION`可用于对视图更新的约束检查

另外, `show tables`命令会将table和view都显示出来. 要判断具体是table还是view, 可以通过`information_schema.TABLES`表中`TABLE_TYPE`字段来判断

#### 物化视图
普通的视图并不保存数据, 数据都是在基本表中的. 物化视图可以保存数据到物理介质中, 这对于复杂统计查询等语句能快速获取结果, 提升性能.
MySQL本身是不支持物化视图的,但我们可以通过创建表的方式,以及配合其他一些工具(比如Trigger)来实现物化视图的功能

### 分区表
分区功能并不是存储引擎支持的, 而是MySQL本身提供的功能. 但并不是所有存储引擎都支持分区:InnoDB, MyISAM是支持的;而CSV,Merge就不支持. 

**分区表主要并不是解决查询速度的问题, 而是解决高可用的问题**

MySQL的分区是水平分区(基于row),而不是垂直分区(基于column).另外, MySQL的分区是局部分区索引(一个分区中既存放数据也存放索引),而不是全局分区索引(分区存放数据, 而索引存放在同一个地方)

可通过命令
```sql
show variables like 'have_partitioning';
```
来查看MySQL是否启用了分区功能. 或者也可通过
```sql
show plugins
```
来查看

mysql对于表分区有这么几个要求:
- 当存在唯一索引时, 分区列必须是唯一索引的组成部分(可以为NULL, 也不一定是完整的唯一索引组成部分)
- 当不存在主键, 唯一索引时, 可以是任何列

#### 分区类型
##### RANGE分区
RANGE分区是一种常用的分区,即根据范围来进行分区. 分区后, 可以发现每个分区一个ibd文件
```sql
create table sales(...)
partition by range (year(date))
(
	partition p2008 value less then (2009),
	partition p2009 value less then (2010),
	partition p2010 value less then (2011)
);
```

分区信息可以在`information_schema.partitions`表中查看

需要注意的是,如果插入的数据不再任何一个分区中, 则会造成插入不成功

分区表对应相应分区数据的删除非常方便, 只需要删除分区即可
```sql
alter table sales drop partition 2009;
```

需要注意的是: 只有某些函数对range分区查询有效, 比如`year(),to_days(),to_seconds(),unix_timestamp()`等等

##### LIST分区 
LIST分区和RANGE分区类似, 只不过RANGE对应的是连续的值范围, LIST对应的是离散的值
```sql
CREATE TABLE a(
	a INT,
	B INT
)
PARTITION BY LIST(b)(
	PARTITION P0 VALUE IN (1,3,5,7,9),
	PARTITION P1 VALUE IN (0,2,4,6,8)
);
```

对于一条sql插入多行记录时, MyISAM存储引擎和InnoDB存储引擎对于LIST分区插入非法值的处理不一致: MyISAM会将非法数据前的所有数据插入. 而InnoDB引擎是作为一个事务来处理的, 因此会整个事务提交失败, 没有记录被插入

##### HASH分区
HASH分区是将数据根据HASH算法均匀的分布到预先定义的各个分区中.使用HASH分区,最好添加`PARTITIONS num`子句, 指明需要分几个区,否则默认只分为一个分区.
```sql
CREATE TABLE a(
	a INT,
	b DATETIME
)
PARTITION BY HASH( YAER(b) )
PARTITIONS 4;
```

MySQL还支持另一种称为LINEAR HASH的分区, 这里不再赘述

##### KEY分区
key分区类似于Hash分区, 不同之处在于Hash分区使用用户定义的函数进行分区, Key分区使用MySQL数据库提供的函数进行分区.比如对于NDB存储引擎, 使用的是MD5函数来实现;而对于其他存储引擎, 使用其内部的哈希函数
```sql
CREATE TABLE a(
	a INT,
	b DATETIME
)
PARTITION BY KEY(b)
PARTITIONS 4;
```

##### COLUMNS 分区
上述四种分区(RANGE,LIST,HASH,KEY),其分区对象都要求是整形的, 如果不是整形, 需要通过函数将其转换为整形. 从MySQL5.5开始,支持对于RANGE和LIST后面加COLUMNS来实现对非整形数据进行分区.
COLUMNS分区支持的数据类型有:
- 所有的整形类型. 比如INT,SMALLINT,TINYINT,BIGINT.注意FLOAT和DECIMAL不支持
- 日期类型: DATE和DATETIME. 其他日期类型不支持
- 字符串类型. 比如CHAR,VARCHAR,BINARY和VARBINARY. BLOB和TEXT不支持

##### 子分区(subpartition)
子分区是在分区的基础上再进行分区,有时候也称为复合分区(composite partitioning).MySQL允许在RANGE和LIST分区上再进行HASH或KEY的子分区
```sql
CREATE TABLE a(
	a INT,
	b DATE
)
PARTITION BY RANGE( year(b) )
SUBPARTITION BY HASH( to_days(b) )
SUBPARTITIONS 2(
	PARTITION P0 VALUES LESS THAN (1990),
	PARTITION P1 VALUES LESS THAN (2000),
	PARTITION P2 VALUES LESS THAN MAXVALUE,
);
```

创建子分区需要注意:
- 每个子分区的数量必须相同
- 要在一个分区表的任何分区上使用SUBPARTITION来明确定义任何子分区,就必须定义所有的子分区
- 每个SUBPARTITION子句必须包括子分区的一个名字
- 子分区的名字必须唯一

#### 分区中的NULL值处理
NULL值可以插入到分区中, 但不同的分区类型对NULL值的处理不尽相同.
- RANGE: NULL值插入到最小的一个分区, 也就是最左边的分区. 因此对于最小分区的删除也会删除NULL值数据, 这点需要注意
- LIST: 一定要在分区中明确指明可接受NULL值, 否则NULL值不能插入分区
- HASH和KEY: 分区函数会将NULL值作为0来处理

#### 分区的性能
再次重申下: 分区的主要作用不在于查询性能的提示,虽然有时候其会起到作用.对应OLAP的应用, 由于需要频繁的查询整张表或大部分表数据, 因此分区对于查询优化是有帮助的. 但对于OLTP的应用, 一般不会出现整表查询,而是通过索引来查询很小的数据. 这时候是否走索引是查询优化的关键. InnoDB中索引是以B+树的方式来存储的. 因此对于100W或是1000W数据,其索引深度可能只相差一级,也就是说是多一次的IO操作. 另外, 对于不正确的分区使用, 有时候不仅不能提升查询效率, 反而会降低查询效率. 比如使用Hash分区, 如果不按主键查询, 则会在每个分区中进行搜索, 这样消费反而低了. 

#### 在表和分区中交互数据
参见P193

