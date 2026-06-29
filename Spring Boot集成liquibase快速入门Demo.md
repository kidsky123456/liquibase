1.什么是liquibase？
---------------

Liquibase是一个用于跟踪、管理和应用数据库变化的开源的数据库重构工具。它将所有数据库的变化（包括结构和数据）都保存在 changelog 文件中，便于版本控制，它的目标是提供一种数据库类型无关的解决方案，通过执行 schema 类型的文件来达到迁移。

Liquibase 特性

*   支持几乎所有主流的数据库，如 MySQL, PostgreSQL, Oracle, Sql Server, DB2 等；
    
*   支持多开发者的协作维护；
    
*   日志文件支持多种格式，如 XML, YAML, JSON, SQL等；
    
*   支持上下文相关逻辑
    
*   生成数据库变更文档
    
*   支持多种运行方式，如命令行、Spring 集成、Maven 插件、Gradle 插件等。
    

2.环境准备
------

```
version: '3'
```

注意my.cnf在windows系统必须为只读，否则忽略

```
docker-compose -f docker-compose.yml -p mysql57 up -d
```

3.代码工程
------

### 实验目标

> 实验mysql数据初始化

### pom.xml

```
<?xml version="1.0" encoding="UTF-8"?>
```

### applocation.properties

```
spring.datasource.url = jdbc:mysql://127.0.0.1:3306/demo?createDatabaseIfNotExist=true&allowMultiQueries=true&useUnicode=true&characterEncoding=utf8&serverTimezone=GMT%2B8&useSSL=false
```

### changlog配置目录

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Wc4rFKffLwTVGAddicu5NnNLl6fTH7aiaqicJGeXh2nkDBCGLkgM0Yqc9ZLQ4xL9Iic0Gb6spexhVERmS8Zl19aA6w/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

也可以使用插件生成，如下图所示

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Wc4rFKffLwTVGAddicu5NnNLl6fTH7aiaq0hZGxHLDzOfdZr7aqmCW17gZBAW8kXynhBAcTqSWNZiajEz3zMopp4A/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

以上只是一些关键代码，所有代码请参见下面代码仓库

### 代码仓库

*   https://github.com/Harries/springboot-demo(liquibase）
    

4.测试
----

启动Spring Boot应用程序，查看启动日志

```
2024-08-05T14:36:52.691+08:00 INFO 26572 --- [ main] liquibase.changelog : Reading from demo.databasechangelog
```

因为我之前已经启动过一次，sql已经被执行了，所以第二次不会再执行。![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Wc4rFKffLwTVGAddicu5NnNLl6fTH7aiaqXVTOcXoMWlyarCYFkxWcdHtS7Lib3XbIbQbHxEhF1m1aSs8J0ljvPrA/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)Liquibase默认会生成databasechangelog和databasechangeloglock表（记录变更日志）

5.引用
----

*   https://docs.liquibase.com/home.html
    
*   http://www.liuhaihua.cn/archives/711043.html

本文转自 <https://mp.weixin.qq.com/s?__biz=MzAxMjY5NDU2Ng==&mid=2651869214&idx=1&sn=8ce5afa35c82045605b80bcea367a1de&chksm=81ad350d1422af8982eeaeacfa21a976a7ff7441274abbad9ae2c4faf3446dfb43e87a780708&scene=27>，如有侵权，请联系删除。