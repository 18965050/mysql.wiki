## 查询

### 逻辑查询语句
![logic-query-order](attachment/img/02/logic-query-order.png)

左外连接(LEFT JOIN)和右外连接(RIGHT JOIN):左外连接返回包括左表中的所有记录和右表中联结字段相等的记录; 右外连接返回包括右表中的所有记录和左表中联结字段相等的记录

LIMIT子句使用是需要注意, 其格式为
```sql
LIMIT n,m
```
表示从n开始的m条记录. 则对于小数据量使用没有什么问题. 但如果是大数据量, 定位到n的位置可能会非常耗时, 效率很低. 

### 物理查询语句

## 子查询
子查询除了使用运算符之外, 还可以加上使用IN,ANY,SOME关键词. 其中, IN,ANY,SOME是等价的, 表示只要任何一个结果满足, 则返回TRUE
ALL关键词此表示必须全部结果满足,才返回TRUE

`NOT IN`和`<> ALL`是等价的

标量子查询指的是查询结果只有一个值, 而多值子查询则返回多个结果. 

独立子查询指不引用外部列的子查询, 相关子查询指引用外部列的子查询

EXISTS: 通常情况下, 我们不建议查询返回使用'*', 但对于EXISTS子查询则无所谓, 因为EXISTS关心的是行数,而不是具体的值.

IN和EXISTS的区别在于IN会返回三种结果: TRUE,FALSE和NULL,而EXISTS只返回TRUE和FALSE. 一般来说, 我们不建议使用EXISTS,因此其会全表扫描外部表. EXISTS适用在外部表比较小且EXISTS子句执行比较快的地方. 

派生表又称为表子查询,是从子查询派生出来的虚拟表中产生的.在使用上有如下限制:
- 列的名称必须唯一
- 某些情况下不支持LIMIT

## 连接和集合操作
### 新旧关联语法
量表或多表关联查询, 有两种语法, 分别是:
- ANSI89 SQL语法
	```sql
	FROM T1,T2
	WHERE <where_condition>
	```

- ANSI92 SQL语法
	```sql
	FROM T1
	<join_type> JOIN T2
	ON on_condition
	WHERE where_condition
	```
	在这种情况下, 对于INNER JOIN WHERE条件可以放入ON条件中,但OUTER JOIN  WHERE条件放入ON条件中可能会有查询含义的变化.  另外, 如果ON子句中的列具有相同的名称, 可以使用USING子句来简化, 比如:
	```sql
	SELECT a.emp_no,first_name,last_name
	FROM employees a
	INNER JOIN dept_manager b
	USING(emp_no)
	WHERE dept_no='d00';
	```

### CROSS JOIN
cross join即为笛卡尔积查询

### INNER JOIN

### OUTER JOIN
MySQL支持LEFT OUTER JOIN和RIGHT OUTER JOIN,但还不支持FULL OUTER JOIN

### NATURAL JOIN
natural join即上面所说的使用using子句, 针对两表关联列名相同的情况. 因此 NATURAL LEFT(RIGHT) JOINI 等同于LEFT(RIGHT) OUTER JOIN和USING的组合.

### STRAIGHT_JOIN
straight join并不是新的连接类型, 而是用户对sql优化器的控制,其会要求MySQL强制先读取左边的表.  

### SELF JOIN

### 多表连接
对于INNER JOIN的多表连接, 可以随意安排表的顺序. 而不会影响查询的结果. 这是由于优化器会自动根据成本评估出访问表的顺序, 实际的表查询顺序并不一定和sql表顺序相同. 

多表的INNER JOIN,也可以将ON过滤条件放在一起. 比如
```sql
SELECT a.emp_no,c.first_name,b.titl, d.dept_name
FROM dept_manager a
[INNER] JOIN (titles b, employees c,departmetns d)
ON
(
	a.emp_no=b.emp_no and
	c.emp_no=a.emp_no and
	d.dept_no=a.dept_no
);
```

### 连接算法
目前MySQL数据库仅支持Nested-Loops Join算法,而其分支MariaDB除了支持Nested-Loops Join算法外, 还支持Classic Hash Join算法. 

Nested-Loops Join根据不同的使用场合, 支持Simple Nested-Loops Join(NLJ)算法和Block Nested-Loops Join(BNL)算法. 

#### Simple Nested-Loops Join算法
Simple Nested-Loops Join算法是从第一张表中每次取出一条记录, 将此记录与嵌套表中的记录进行比较.  
如果嵌套的内部表关联列有索引, Simple Nested-Loops Join算法可以利用索引的特性来进行快速的匹配. 

在INNER JOIN连接中, 前面说过了MySQL优化器会自动优化选择外部表和嵌套表. 一般情况下, 优化器会选择连接列含有索引的作为内部表, 如果内外表关联列都有索引, 则选择数据量小的作为外部表.

#### Block Nested-Loops Join算法
不同于Simple Nested-Loops Join是将外表的每条记录对内表进行循环匹配, Block Nested-Loops Join可以一次读取外表的多条记录并在内表进行循环匹配, 这样就减少了循环的次数, 提升了效率. Block Nested-Loops Join非常适合于关联列没有索引的情况(这种情况下是全表扫描).
MySQL使用Join Buffer的原则是:
-  系统变量`join_buffer_size`决定了Join Buffer的大小
-  Join Buffer可被用于连接是ALL,INDEX和RANGE的类型
-  每次连接使用一个Join Buffer, 因此多表的连接可以使用多个Join Buffer
-  Join Buffer在连接发生之前进行匹配, 在SQL语句执行完后进行释放
-  Join Buffer只存储需要进行查询操作的相关列数据, 而不是整行数据. 

在MySQL5.6版本及MariaDB5.3版本后, Join Buffer可被用于OUTER JOIN

#### Classic Hash Join算法
Classic Hash Join算法先将外部表中数据放入Join Buffer中, 然后根据键值产生一张散列表,这是第一阶段, 称为build阶段. 随后读取内部表中的一条记录, 对其应用散列函数,将其和散列表中的数据进行比较,这是第二阶段, 称为probe阶段. 

Classic Hash Join只能应用于等值的连接操作中, 而不能用于非等值的连接操作. 

使用这个算法, 需要:
- 设置`join_cache_level`大于等于4
	```sql
	SET join_cache_level=4+
	```
- 显式的打开优化器
	```sql
	SET optimizer_switch='join_cache_hashed=on'
	```

### 集合操作(UNION, UNION ALL)
集合操作要求两个输入必须拥有相同的列数. 如果类型不同, MySQL会自动进行隐式转换. 结果列名由第一个输入决定

UNION默认为DISTINCT UNION, 会对集合数据去重. 如果不要求去重, 可以使用UINION ALL

## 聚合和旋转操作
MySQL目前支持的聚合函数有:
![group-support-functions](attachment/img/02/group-support-functions.png)

这里简单说明下GROUP_CONCAT函数, 其使用语法为:
```sql
GROUP_CONCAT [DISTINCT] expr [,expr...]
[ORDER BY {unsigned_integer|col_name|expr}
[ASC}DESC] [,col_name...]]
[SEPARATOR str_val]]
```

## 游标
在MySQL数据库中, 游标可以在存储过程和函数(stored routine),以及触发器(trigger)和事件(event)中使用. 游标需要和handler一起使用, 并且游标要在handler之前定义. 
游标有如下3个属性:
- Asensitive: 数据库也可以选择不复制结果集
- Read Only: 不可更新
- Nonscrollable: 游标只能一个方向行进,并且不可以跳过任何一行数据

### 使用
```sql
DECLARE cursor_name CURSOR FOR select_statement

OPEN cursor_name

DETACH cursor_name INTO var_name [,var_name]...

CLOSE cursor_name
```

## 事务编程