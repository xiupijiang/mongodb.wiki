# 熟悉MongoDB的使用
1.最基本的文档的读写更新删除

2.各种不同类型的索引的创建与使用

3.复杂的聚合查询

4.对数据集合进行分片，在不同分片间维持数据均衡

5.数据备份与恢复

6.数据迁移
# 简单运维
1.部署MongoDB集群

2.处理多种常见的故障（1.单节点失效，如何恢复工作2.数据库意外被杀死如何进行数据恢复3.数据库发生拒绝服务时如何排查原因4.数据库磁盘满时如何处理）
# MongoDB相关的网站
1.[MongoDB官网](https://www.mongodb.org)

2.[MongoDB中文官网](http://www.mongoing.com)

3.[MongoDB文档地址](http://docs.mongoing.com)

4.[MongoDB的github](https://github.com/mongodb)

5.[MongoDB的jira](http://jira.mongodb.org)

6.两个google groups：mongodb-user与mongo-cn
# 数据库
数据库的概念：1.有组织地存放数据2.按照不同上午需求进行查询

数据的分类：1.SQL数据库：支持sql语言的数据库 Oracle，mysql...2.NOSQL数据库：不支持sql语言的数据库。Redis，MongoDB...

数据库区别：SQL数据库 1.实时一致性，2.事务，3.多表联合查询。  NOSQL数据库1.简单便捷，2.方便拓展，3.更好的性能。    
# 为什么要选择MongoDB
1.无数据结构限制（1.没有表结构的概念，每条记录可以有完全不同的结构2.业务开发方便快捷3.sql数据库需要事先定义表结构在使用`{name："小明"，sex："男"}{name："小红"，address："北京"}{name："小兰"，home：[{"甘肃"}，{北京}]}`）         

2.完全的索引支持（1.redis的key-value2.hbase的单索引，二级索引需要自己实现。`单键索引，多键索引：{x:1，y:1}数组索引：["apple","lemon"]全文索引："i am a little bird."(中文)地理位置索引：2D`）      

3.方便的冗余与拓展（1.复制集保证数据安全2.分片拓展数据规模）      

4.良好的支持（1.完善的文档。2.完全的驱动支持。）
# MongoDB安装与配置
               




