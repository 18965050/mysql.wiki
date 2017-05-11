## SQL编程

### MySQL数据库历史
SQL编程的三个阶段:
- 面向过程化的SQL编程阶段
- 面向集合的SQL编程阶段
- 面向融合的SQL编程阶段

## 数据类型

### 两个类型属性
- UNSIGNED: 无符号,即原来第一位用于表示符号的现在不表示了. 建议不要使用此属性, 否则在一些情况下(比如两数相减)会有问题(这可以通过SQL_MODE设置为NO_UNSIGNED_SUBTRACTION来解决).
- ZEROFILL: 位数不足自动补足. 比如如果字段a类型为INT(4),当插入1后, 显示为1. 如果类型为INT(4) ZEROFILL,则显示0001. 注意,一旦添加ZEROFILL, 数据库自动为列添加UNSIGNED属性

### SQL_MODE
强烈建议将SQL_MODE设置为严格模式.其配置项有:
- STRICT_TRANS_TABLES: 该模式下, 如果一个值不能插入到一个事务表(比如使用InnoDB存储引擎的表),则中断当前的操作不影响非事务表(比如使用MyISAM存储引擎的表)
- ALLOW_INVALID_DATES: 该选项并不完全对日期的合法性做校验. 只检查月份是否在`1~12`之间,日期是否在`1~31`之间. 该模式仅对DATE和DATETIME有效, 对TIMESTAMP无效
- ANSI_QUOTES: 启用后, 不能用双引号来引用字符串,因为其将被解释为识别符. 
- ERROR_FOR_DIVISION_BY_ZERO: 不允许除数为0
- HIGH_NOT_PRECEDENCE: 提示NOT运算符的优先级. 比如 `NOT a BETWEEN b AND c`会被解释为`NOT (a BETWEEN b AND c)`
- IGNORE_SPACE: 允许函数名和"("之间有空格存在. 启用该选项后, 要访问保存为关键字的数据库,表或列名,用户必须引用该选项. 
- NO_AUTO_CREATE_USER: 禁止GRANT创建密码为空的用户
- NO_AUTO_VALUE_ON_ZERO: 该选项影响列为自增长的插入. 默认情况下, 对自增长列插入0或NULL值表示值需要自动生成. 如果就想插入0, 这可启动此配置
- NO_BACKSLASH_ESCAPES: 反斜杠'\'作为普通字符而非转义字符
- NO_DIR_IN_CREATE: 创建表时忽略所有INDEX_DIRECTORY和DATA_DIRECTORY的选项
- NO_ENGINE_SUBSTITUTION: 需要需要的存储引擎被禁用或未编译, 那么抛出错误. 默认则是使用默认的存储引擎替代,并非抛出异常
- NO_UNSIGNED_SUBTRACTION: 启用后, 两个UNSIGNED类型相减返回UNSIGN类型
- NO_ZERO_DATE: 对于'0000-00-00 00:00:00'这种非法日期不允许插入.
- NO_ZERO_IN_DATE: 不允许日期和月份为零. 比如'2011-00-01'或'2011-01-00'不允许插入
- ONLY_FULL_GROUP_BY: 对于GROUP BY聚合操作, 如果SELECT中的列没有在GROUP BY中出现,则是非法的.
- PAD_CHAR_TO_FULL_LENGTH: 对CHAR类型数据, 不要截断空洞数据(即自动填充值为0x20的数据)
- PIPES_AS_CONCAT: 将'||'视为字符串连接操作符而非或运算符. 
- REAL_AS_FLOAT: 将REAL类型视为FLOAT类型,而不是默认的DOUBLE类型
- STRICT_ALL_TABLES: 对所有引擎的表均采用严格模式. 此配置使用时需特别小心

下面几种设置为选项的组合
- ANSI: 等同于REAL_AS_FLOAT,PIPES_AS_CONCAT和ANSI_QUOTES,IGNORE_SPACE的组合
- ORACLE: 等同于PIPES_AS_CONCAT,ANSI_QUOTES,IGNORE_APACE,NO_KEY_OPTIONS,NO_TABLE_OPTIONS,NO_FIELD_OPTIONS和NO_AUTO_CREATE_USER的组合
- TRADITIONAL: 等同于STRICT_TRANS_TABLES,STRICT_ALL_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER和NO_ENGINE_SUBSTITUTION组合
- MSSQL: 等同于PIPES_AS_CONCAT,ANSI_QUOTES,IGNORE_SPACE,NO_KEY_OPTIONS,NO_TABLE_OPTIONS和NO_FIELD_OPTIONS的组合
- DB2:等同于PIPES_AS_CONCAT,ANSI_QUOTES,IGNORE_SPACE,NO_KEY_OPTIONS,NO_TABLE_OPTIONS和NO_FIELD_OPTIONS的组合
- MYSQL323: 等同于NO_FIELD_OPTIONS和HIGH_NOT_PRECEDENCE的组合
- MYSQL40: 等同于NO_FIELD_OPTIONS和HIGH_NOT_PRECEDENCE的组合
- MAXDB: 等同于PIPES_AS_CONCAT,ANSI_QUOTES,IGNORE_SPACE,NO_KEY_OPTIONS,NO_TABLE_OPTIONS,NO_FIELD_OPTIONS和NO_AUTO_CREATE_USER的组合

### 日期和时间
MySQL中有5种日期和时间相关的数据类型
![mysql-date-types](attachment/img/01/mysql-date-types.png)

#### DATE和DATETIME
MySQL中对日期的校验非常的宽松, 但我们最好按照标准的`YYYY-MM-DD HH:MM:SS`格式来进行. 在MySQL5.5(包括)版本前,DATETIME类型不支持保存到毫秒和微秒.在MySQL5.6.4版本后, 添加了此支持 

#### TIMESTAMP
TIMESTAMP和DATETIME的显示结果是一样的,都是固定的`YYYY-MM-DD HH:MM:SS`格式.不同的是, 其占4个字节,显示的范围是'1970-01-01 00:00:00'到'2038-01-19 03:14:07'

#### YEAR和TIME
YEAR占用一个字节,在定义时可以指定显示的宽度为YEAR(4)或YEAR(2).
对于YEAR(4),显示年份的范围是`1901_2155`,对于YEAR(2),显示年份范围是`1970~2070`
TIME占用3个字节, 显示范围是`'-838:59:59~838:59:59'`,TIME不仅用于表示时间, 还可以表示时间差(这也是为什么取值范围可以为负数或大于23)

#### 日期和时间相关函数
NOW(),CURRENT_TIMESTAMP(),SYSDATE().
NOW()和CURRENT_TIMESTAMP()等价, 表示执行当前SQL语句的时间
SYSDATE()表示执行当前函数的时间

DATE_ADD(), DATE_SUB() 
DATE_FORMAT()

### 数字类型

#### 整形
![mysql-number-types](attachment/img/01/mysql-number-types.png)

#### 浮点型(非精确类型)
FLOAT, DOUBLE, REAL均表示非精确的浮点型. MySQL中, 0到23的精度对应FLOAT列的4字节单精度, 24~53的精度对应DOUBLE列的8字节双精度.

MySQL将DOUBLE视为DOUBLE PRECISION(标准扩展)的同义词, 将REAL视为DOUBLE PRECISION(非标准扩展)的同义词.  

#### 高精度类型
DECIMAL和NUMERIC在MySQL中被视为相同的类型. 

#### 位类型
BIT类型可用来表示二进制的数据.其占用空间为`(M+7)/8`字节. 如果需要查看数据值, 可通过HEX()函数来转换.  

### 字符类型
MySQL默认使用的是latin1的字符集. 这点对于使用中文等存储需要注意. 最好统一修改为UTF8的字符集. 
```sql
[mysqld]
default-character-set=utf8		#或
character_set_server=utf8
```

unicode和utf8的区别: unicode是字符编码, 不是字符集.使用0~0x10FFFF来映射世界上所有的文字和符号, 因此最多可容纳1114112个字符,或者说是码位. 码位就是可以分配给字符的数字. utf8,utf16,utf32都是将数字转换到程序数据的编码方案.

MySQL有个比较强悍的地方在于, 可以对表中的每个字符类型字段设置字符集.   

#### 排序规则
排序规则指对指定字符集下不同字符的比较规则. 其特性有:
- 两个不同的字符集不能有相同的排序规则
- 每个字符集有个默认的排序规则
- 有一些常用的命名规则, 比如`_ci`结尾的表示大小写不敏感(case insensitive),`_cs`表示大小写敏感(case sensitive),`_bin`表示二进制的比较(binary)

`SHOW CHARSET LIKE`命令可以查看每个字符集的默认排序规则

让我们举个例子来说明排序规则对数据查询的影响. 
utf8默认的排序规则是`utf8_general_ci`,表示对数据大小写不敏感, 如果我们插入两条数据a和A,则查询时where条件为判断字段是否等于a, 查询结果会返回两条记录. 如果我们修改字段结构
```sql
alter table t modify column a VARCHAR(10) COLLATE utf8_bin;
```
再去查询时就只会返回一条记录了. 

#### CHAR和VARCHAR
这是最常使用的两种字符串类型. CHAR用于保存固定长度的字符串, VARCHAR用于保存变长字符类型. 对于CHAR类型, 长度范围是`0~255`,而对于VARCHAR,长度范围是`0~65535`.需要注意的是, 这里长度指的是字符长度,而不是字节长度. 

对于CHAR类型, MySQL在进行数据存储时会自动进行右边填充(right padding), 而查询时的数据显示又会将填充字符(0x20)删除(除非sql_mode设置了PAD_CHAR_TO_FULL_LENGTH). 

length()函数返回的是字节长度, 而char_length()函数返回的是字符长度. 

#### BINARY和VARBINARY
BINARY和VARBINARY类似于CHAR和VARCHAR, 不同时BINARY保存的是字节,而不是字符. 因此对于BINARY(1)类型的字段,是不能放入GBK字符集的汉字的, 因为一个汉字在GBK是用两个字节保存的. 但CHAR(1)则可以放. 

#### BLOB和TEXT
BLOB用来存储二进制大数据类型, TEXT用于存储字符大数据类型. 
BLOB拥有的类型包括:
- TINYBLOB(2的8次方)
- BLOB(2的16次方)
- MEDIUMBLOB(2的24次方)
- LONGBLOB(2的32次方)

TEXT拥有的类型包括:
- TINYTEXT(2的8次方)
- TEXT(2的16次方)
- MEDIUMTEXT(2的24次方)
- LONGTEXT(2的32次方)

BLOB列和TEXT类不能有默认值

#### ENUM和SET
ENUM和SET都是集合类型. 不同的是ENUM类型最多可枚举65536个元素, 而SET类型最多枚举64个元素. 
