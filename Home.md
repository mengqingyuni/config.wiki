


# mysql5.7版本  GROUP BY 问题


@[TOC](文章目录)

</font>

<hr style=" border:solid; width:100px; height:1px;" color=#000000 size=1">

# 前言

<font color=#999AAA >
		MySQL 5.7.5及更高版本实现了对功能依赖性的检测。 如果启用了ONLY_FULL_GROUP_BY SQL模式（默认情况下为MySQL），MySQL将拒绝选择列表，HAVING条件或ORDER BY列表引用未在GROUP BY子句中命名且在功能上不依赖于它们的未聚合列的查询 。 （在5.7.5之前，MySQL不会检测到功能依赖性，并且默认情况下未启用ONLY_FULL_GROUP_BY。有关5.7.5之前的行为的说明，请参见《 MySQL 5.6参考手册》。）
</font>

<font color=#999AAA >
		如果禁用了ONLY_FULL_GROUP_BY，则对标准SQL使用GROUP BY的MySQL扩展将允许选择列表，HAVING条件或ORDER BY列表引用未聚合的列，即使这些列在功能上不依赖于GROUP BY列也是如此。 这使MySQL接受前面的查询。 在这种情况下，服务器可以从每个组中自由选择任何值，因此，除非它们相同，否则选择的值是不确定的，这可能不是您想要的。 此外，通过添加ORDER BY子句不能影响从每个组中选择值。 选择值之后，将进行结果集排序，并且ORDER BY不会影响服务器在每个组中选择哪个值。 禁用ONLY_FULL_GROUP_BY很有用，主要是因为您知道由于数据的某些属性，每个未聚合列中未在GROUP BY中命名的所有值对于每个组都是相同的。
</font>
**你也可以通过使用ANY_VALUE（）引用未聚合的列，您可以在不禁用ONLY_FULL_GROUP_BY的情况下达到相同的效果**
<hr style=" border:solid; width:100px; height:1px;" color=#000000 size=1">


# 实践
<font color=#999AAA >
	通过阅读前言 我们应该基本了解了。接下来我就大家去了解一下。针对上面的问题。上面也说了有两种方式。
</font>

 ##  一. 问题
 	
###  1. 首先 SELECT @@session.sql_mode（**sql_mode是一组语法校验规则**） 查看一下
```bash
mysql> SELECT @@session.sql_mode;
+-------------------------------------------------------------------------------------------------------------------------------------------+
| @@session.sql_mode                                                                                                                        |
+-------------------------------------------------------------------------------------------------------------------------------------------+
| ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION |
+-------------------------------------------------------------------------------------------------------------------------------------------+
1 row in set (0.05 sec)

mysql> 
```

上面我们可以看到ONLY_FULL_GROUP_BY校验规则（**对于GROUP BY聚合操作，如果在SELECT中的列，没有在GROUP BY中出现，那么这个SQL是不合法的，因为列不在GROUP BY从句中**）



```bash
mysql> SELECT val.id,val.part_id,val.part_name,products.product_name  FROM design_odoo_part val 
                LEFT JOIN design_odoo_product products ON val.product_id = products.product_id
                WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id
                 ORDER BY  val.id desc LIMIT 0,10;
                
1055 - Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 
'fancy-poseidon.val.id' which is not functionally dependent on columns in GROUP BY clause;
 this is incompatible with sql_mode=only_full_group_by
```


```bash
上面这几个val.part_id,val.part_name,products.product_name字段都不在聚合中。所以不合法。我们把这几个字段去掉看看。
可以看到去掉之后就合法了。

SELECT val.part_id  FROM design_odoo_part val 
                LEFT JOIN design_odoo_product products ON val.product_id = products.product_id 
                 WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id  desc LIMIT 0,10;
+---------+
| part_id |
+---------+
|      48 |
|      46 |
|      17 |
+---------+

下面 这个sum(val.id)字段 是聚合函数 一般会和GROUP BY 一起用
mysql> SELECT val.part_id,sum(val.id)  FROM design_odoo_part val 
                LEFT JOIN design_odoo_product products ON val.product_id = products.product_id 
                 WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id  desc LIMIT 0,10;
+---------+-------------+
| part_id | sum(val.id) |
+---------+-------------+
|      48 | 5           |
|      46 | 1           |
|      17 | 2           |
+---------+-------------+
3 rows in set (0.08 sec)
```

```bash
下面报错是应为 ORDER BY  val.id 没有用GROUP BY中合法的字段，没有找到依赖关系。
mysql> SELECT val.part_id  FROM design_odoo_part val 
       LEFT JOIN design_odoo_product products ON val.product_id = products.product_id  
       WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id ORDER BY  val.id desc LIMIT 0,10;
1055 - Expression #1 of ORDER BY clause is not in GROUP BY clause and contains nonaggregated column 
'fancy-poseidon.val.id' which is not functionally dependent on columns in GROUP BY clause;
 this is incompatible with sql_mode=only_full_group_by
```

```bash
SELECT val.part_id  FROM design_odoo_part val 
                LEFT JOIN design_odoo_product products ON val.product_id = products.product_id 
                 WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id  desc LIMIT 0,10;
+---------+
| part_id |
+---------+
|      48 |
|      46 |
|      17 |
+---------+
```
# 二 解决

## 1. 第一种方式就是禁用他可以在mysql.in进行配置。写入下面的代码重启mysql就可以。写法和以前一样
 
```bash
sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
```

```bash

mysql> SELECT @@session.sql_mode;
+----------------------------------------------------------------------------------------------------+
| @@session.sql_mode                                                                                 |
+----------------------------------------------------------------------------------------------------+
| STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION |
+----------------------------------------------------------------------------------------------------+
1 row in set (0.02 sec)
```

## 2.你也可以通过使用ANY_VALUE（）引用未聚合的列，您可以在不禁用ONLY_FULL_GROUP_BY的情况下达到相同的效果
```bash
mysql> SELECT val.id,val.part_id,val.part_name,products.product_name  FROM design_odoo_part val 
                LEFT JOIN design_odoo_product products ON val.product_id = products.product_id
                WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id
                 ORDER BY  val.id desc LIMIT 0,10;
                
1055 - Expression #1 of SELECT list is not in GROUP BY clause and contains nonaggregated column 
'fancy-poseidon.val.id' which is not functionally dependent on columns in GROUP BY clause;
 this is incompatible with sql_mode=only_full_group_by
```

```bash
mysql> SELECT ANY_VALUE(val.id),val.part_id,ANY_VALUE(val.part_name),ANY_VALUE(products.product_name)  FROM design_odoo_part val 
                LEFT JOIN design_odoo_product products ON val.product_id = products.product_id  WHERE   1=1  and products.company_id = 10001 GROUP BY val.part_id ORDER BY  ANY_VALUE(val.id) desc LIMIT 0,10;
+-------------------+---------+--------------------------+----------------------------------+
| ANY_VALUE(val.id) | part_id | ANY_VALUE(val.part_name) | ANY_VALUE(products.product_name) |
+-------------------+---------+--------------------------+----------------------------------+
|                 5 |      48 | 封面                     | 2021台历晒微喷输出               |
|                 2 |      17 | 护封                     | 艺术家                           |
|                 1 |      46 | 艺术家标签               | 艺术家                           |
+-------------------+---------+--------------------------+----------------------------------+
3 rows in set (0.16 sec)
```

## 三.这种方式不推荐使用，可以借助php Java 等 进行循环if判断筛选值等方法。



# 总结
希望对大家所有帮助。由于本人水平有限，有错误 欢迎指正。如果大家还有些疑惑。建议仔细看下[mysql5.7手册](https://dev.mysql.com/doc/refman/5.7/en/group-by-handling.html)


# 参考：
[mysql5.7手册](https://dev.mysql.com/doc/refman/5.7/en/group-by-handling.html)





