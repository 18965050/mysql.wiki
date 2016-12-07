## 索引和算法

### InnoDB存储引擎索引
InnoDB支持的索引包括:
- B+树索引
- 全文索引
- 哈希索引(这个是自适应的, InnoDB自动根据表使用情况判断是否生成哈希索引, 不能人为干预)

对应B+树索引,需要注意的是并不是直接找到给定键对应的行, 而是找到行所在的页, 加载到内存中,并从内存中读取该行

### 数据结构和算法
这块关于B+树演进的算法说明比较复杂, 没有细看. 

表索引可通过
```sql
show index from <tableName>;
```
来查看, 其返回结果有:
- table: 索引所在表名
- non_unique: 是否为唯一索引. 0: 是,1:否
- key_name: 索引名称
- seq_in_index: 索引中该列的位置
- column_name: 索引列的名称
- collation:列以什么方式存储在索引中. 可以是A或NULL.B+树总是A, 表示排序.如果使用Hash存储引擎建立Hash索引, 显示为NULL
- cardinality: 这个是很重要的一个指标.表示索引中唯一值的数量的预估值.`cardinality/表记录行数`应尽可能等于1. 如果值非常小, 需要考虑是否可以删除此索引
- sub_part:是否是列的部分被索引. 不是的情况下该字段为NULL;是的话显示该字段前N个字符被索引
- packed: 是否被压缩. 不是为NULL
- null:索引列是否含有NULL值. 没有则为NULL值
- index_type:索引类型
- comment: 注释
- index_comment:索引注释

cardinality并不是实时更新的,可通过命令:
```sql
analyze table <tableName>;
```
来手动更新

### Online DDL
在MySQL5.6版本后, MySQL开始支持Online DDL,允许在进行DML操作的同时支持对表结构的修改.虽然在之前的版本中也支持在线DDL表结构修改, 但实现并不是很好(比如通过临时表或复制表来实现). 其对索引的修改语法为:
```sql
ALTER TABLE tbl_name
| ADD {INDEX|KEY} [index_name]
[index_type] (index_col_name,...) [index_option]...
ALGORITHM [=] {DEFAULT|INPLACE|COPY}
LOCK [=] {DEFAULT|NONE|SHARED|EXCLUSIVE}
```
ALGORITHM指定了创建或删除索引的算法,COPY表示按照MySQL5.1版本之前的工作模式,即创建临时表的方式. INPLACE表示创建或删除索引不需要创建临时表. DEFAULT表示根据参数`old_alter_table`的值来决定是COPY还是INPLACE算法(此值默认为OFF,表示采用INPLACE算法).

LOCK说明如下:
- NONE: 添加或删除索引,不对目标表添加任何锁
- SHARE: 对目标表添加共享锁. 可以读, 但不能写
- EXCLUSIVE: 对目标表添加独占锁.类似COPY方式的创建, 但不会创建临时表
- DEFAULT:依据是否支持NONE-->SHARE-->EXCLUSIVE顺序的方式来进行相应锁的添加 

Online DDL的原理是创建或删除索引时, 对于数据的DML操作全部放入一个由参数`innodb_online_alter_log_max_size`(默认为128m)确定大小的缓存. 等索引创建或删除成功后,再重做到应用表中 

### Cardinality统计
前面说到, Cardinality是个估计值, 其再不同存储引擎中统计方式是不一样的. 
在InnoDB存储引擎中有两种更新方式:
- 上一次统计后表中的数据有1/16发生了变化
- stat_modified_counter>2000000000, 这个针对数据没进行增删,而只是修改的情况

这两种统计方式均采用采样(Sampling)的方式(否则数据量太大,会很耗时),采样页面数量由参数`innodb_stats_sample_pages`来决定.

另外,参数`innodb_stats_method`确定对NULL值采用何种方式进行统计, 其取值可以有:
- nulls_equal: 表明将NULL值记录作为相同的记录, 默认
- nulls_unequal: 表明将NULL值记录作为不同的记录
- nulls_ignored: 表明将NULL值记录忽略, 不做统计

由于是采用统计, 因此在不修改数据的情况下, 两次通过`show index from <tableName>`获取到的Cardinality值可能不相同. 除非数据量很小,采样页数(innodb_stats_sample_pages)完全覆盖所有数据的情况. 

InnoDB1.2版本提供了更多的关于Cardinality统计的参数:
![innodb-cardinality-params](attachment/img/5/innodb-cardinality-params.png)

### B+树索引使用
### 单个索引
这个不多说了, 所有主要用在表少量数据的查询上. 对于像性别等字段建立索引并不合适

### 联合索引
即一个索引由多个列组成. 联合索引的一个好处是索引内, 后一个字段在同一个前一个字段的数据都已经经过了排序, 这样在多条件查询时可以减少排序的次数

联合索引对搜索条件和索引字段完全顺序匹配或只匹配第一个字段都有效, 但对搜索条件中不顺序匹配的字段则无效

### 覆盖索引
MySQL可以利用索引返回SELECT 列表中的字段。而不必根据索引再次读取数据文件。包含所有满足查询需要的数据的索引成为覆盖索引(Covering Index)。也就是平时所说的不需要回表操作。

### 优化器不使用索引和索引提示
MySQL优化器有时候不会根据索引字段去进行搜索查询,而是通过优化器的判断来决定采用何种扫描方式,这点可通过索引提示(index hint)明确说明使用哪个索引. 这点和Oracle类似

### Multi-Range Read优化
MySQL版本开始支持MRR优化, 其会将随机访问转换为较为顺序的数据访问,减少磁盘的随机访问,提示查询性能.可通过
```sql
show variables like 'optimizer_switch';
```
输出中的`mrr`是否为ON来判断是否开启MRR.

### Index Condition Pushdown优化
ICP优化也是MySQL5.6开始支持的一种根据索引进行查询的优化方式. 之前的数据当进行索引查询时, 首先根据索引来查找记录, 再根据where条件来过滤记录. 在支持ICP后,MySQL数据库会在取出索引的同时判断是否可以进行where条件的过滤

### 哈希算法
基本思路是字典哈希+链式冲突解决机制

### 全文检索
InnoDB从1.2.x版本开始支持全文检索, 其采用的是倒排索引的方式来实现的(类似于Lucene):即按照`{单词,(单词所在的文档ID,在文档中的具体位置)}`形式进行存储
