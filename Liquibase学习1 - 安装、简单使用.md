 

#### 文章目录

*   *   [概述](#_3)
    *   *   [环境](#_11)
        *   *   [软件程序](#_13)
            *   *   [安装](#_15)
                *   *   [Windows](#Windows_17)
                    *   [Linux](#Linux_32)
                    *   [GitHub Action - 自动化工作流](#GitHub_Action___69)
                *   [常用命令](#_75)
                *   *   [免费](#_77)
                    *   [收费](#_232)
                *   [使用](#_288)
                *   *   [generate-changelog-配置文件 - liquibase.properties](#generatechangelog__liquibaseproperties_291)
                    *   [update - 将变更表变化内容真正作用于数据库中](#update___335)
                    *   [update-sql - 仅用于生成真正的SQL语句](#updatesql__SQL_351)
                    *   [db-doc - 数据库文档生成](#dbdoc___361)
                    *   [lock - 锁，liquibase同一时间仅能一个用户去变更数据库结构](#lock__liquibase_381)
                    *   [snapshot - 记录某时刻的数据库结构快照](#snapshot___398)
                    *   [diff - 两个数据库之间表结构比对工具](#diff___414)
                    *   [diff-changelog - 生成一个与源库结构之间表结构差异的changelog文件](#diffchangelog__changelog_429)
                    *   [rollback-count、rollback-count-sql - 回滚某个changelog文件最新部署的某N条变更,以及查看待回滚的SQL](#rollbackcountrollbackcountsql___changelogNSQL_445)
                    *   [rollback-to-date、 rollback-to-date-sql - 回滚某个changelog文件最新部署到某天日期的结构，以及查看待回滚的SQL](#rollbacktodate_rollbacktodatesql__changelogSQL_457)
            *   [Java](#Java_472)
            *   *   [SpringBoot](#SpringBoot_476)
        *   [内置表-只要运行则自动生成两个表用来记录liquibase的运行情况](#liquibase_667)
        *   [databaseChangeLog文件语法](#databaseChangeLog_700)
        *   *   [XML](#XML_703)
            *   *   [最简单Demo](#Demo_707)
                *   [changeSet - 执行的变更节点](#changeSet___775)
                *   [Preconditions-先决条件](#Preconditions_789)
                *   *   [preConditions的属性](#preConditions_796)
                    *   [案例讲解](#_833)
                *   [include、includeAll-databaseChangeLog文件的囊括，更细化的管理数据库变更](#includeincludeAlldatabaseChangeLog_875)

### 概述

> **官网文档：** https://docs.liquibase.com/concepts/changelogs/working-with-changelogs.html  
>    
> **支持的数据库：** https://docs.liquibase.com/install/supported-databases.html

#### 环境

##### 软件程序

###### 安装

###### Windows

> **下载地址：** https://github.com/liquibase/liquibase/releases

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/38ec8e89ee8dd03b8e1f7590c4e7978e.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/71518cfd7ab88a4b62fea4e3f38ef821.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/7006f5dee1deda153cf4582f82507a1b.png#pic_center)

###### Linux

> **下载地址：** https://github.com/liquibase/liquibase/releases

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/dc028648f9f71d9308c1374fe7cd47c3.png#pic_center)

```java
//wget  右键上面图片的选项，获取下载地址
wget https://github.com/liquibase/liquibase/releases/download/v4.12.0/liquibase-4.12.0.tar.gz

//解压
tar -zxxf liquibase-4.12.0.tar.gz

//编辑
vi /etc/profile
//  文件/etc/profile里面末尾添加如下内容
PATH=$PATH:/www/server/liquibase


//让文件/etc/profile在系统中重新生效
source /etc/profle


//查看liquibase命令是否可用
liquibase --help
liquibase --version
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/89169692785d508038c1ea3ffe9b1d19.png#pic_center)

###### GitHub Action - 自动化工作流

> **官方文档：** https://docs.liquibase.com/workflows/liquibase-community/setup-github-actions-workflow.html

###### 常用命令

###### 免费

```java
//版本
liquibase --version

//查看liquibase支持的所有命令
liquibase --help

//查看此个命令支持的参数选项信息
liquibase 命令 --help

//查看目标数据库是否能连接成功、pro证书信息是否有效（使用高级命令）
//当前目录需要有liquibase.properties文件
liquibase status

//前提：当前目录必须有liquibase.properties文件
//基于数据库信息生成一份原始changeLogFile文件
//数据库结构快照备份，备份完之后修改liquibase.properties的地址，运行 liquibase update 可快速迁移无需一个一个创建
liquibase generate-changelog

//前提：当前目录必须有liquibase.properties文件以及liquibase.properties定义的changeLogFile文件
//基于liquibase.properties属性里面定义的changeLogFile文件来更新、修改数据库
liquibase update


//前提：当前目录必须有liquibase.properties文件以及liquibase.properties定义的changeLogFile文件
//基于liquibase.properties属性里面定义的changeLogFile文件来更新、修改数据库（最多仅更新10个未部署的<changgeset>的语句，如果某个changeset之前已经部署过就不算）
liquibase updateCount 部署changeset节点的个数

//前提：当前目录必须有liquibase.properties文件以及liquibase.properties定义的changeLogFile文件
//基于changeLogFile的文件生成具体的真正可在数据库运行的SQL语句 == 仅仅生成SQL语句不会在数据库中生效，如果想让SQL语句的数据库生效请使用 liquibase update
liquibase update-sql


//其实就是展示databasechangelog的记录：FILENAME、ID、AUTHOR、DEPLOYMENT_ID
liquibase history


//比对数据库结构
//选项参数参看：liquibase diff --help 
//liquibase diff
//将比对结果保存在当前目录的diff.txt目录中  == 结果形式看下面的图片即可
//liquibase diff   --outputFile=diff.txt
//将比对结果保存在当前目录的diff.json目录中，且内容格式是json，结构化数据
//liquibase diff  --format=json --outputFile=diff.json
liquibase diff

//生成的文件，表示当前目标数据库在源库表结构相差的东西
//生成的文件最后可以使用（使得目标库与源库结构一致）：liquibase update --changelog-file=diffChangelog.xml  
liquibase diff-changelog --changelog-file=diffChangelog.xml

//生成数据库结构、changlog文件内容显示 -- 仅能生成html文档
liquibase db-doc --output-directory=文档输出目录


//查看当前是否有用户在运行liquibase更改数据库结构 == 即表DATABASECHANGELOGLOCK是否有LOCKED=1的记录
liquibase list-locks

//释放锁 = 将表DATABASECHANGELOGLOCK的LOCKED=1的记录，修改LOCKED=0且将被锁的开始时间LOCKGRANTED、使用锁的IP地址LOCKEDBY都置空
//一般来说用不上，因为liquibase正常变更、退出会自动释放锁，如果非正常退出可能锁的状态没来得及释放，需要你手动执行该条命令释放，或者直接去数据库修改锁状态设为0即可
liquibase release-locks


//数据库结构快照 == 感觉跟 generate-changgelog差不多 == 文件存放在当前目录下
liquibase --outputFile=snapshot.text  snapshot --snapshot-format=text
liquibase --outputFile=snapshot.yml  snapshot --snapshot-format=yml
liquibase --outputFile=snapshot.json  snapshot --snapshot-format=json

//表结构回滚
liquibase rollback 标签名

//基于某个changelog文件，表结构回滚最新部署的某几条变更（将SQL作用到数据库，建议使用这条命令前，先用 rollback-count-sql确认一下SQL语句）
liquibase rollback-count  回滚最新部署的条数
//基于某个changelog文件，表结构回滚最新部署的SQL查看（未作用SQL部署到数据库，仅是看SQL的命令而已）
liquibase rollback-count-sql 回滚最新部署的条数




//表结构回滚到某一个时间节点的部署 == 原本部署的是新增，回滚即是删除，如果原本部署的是删除，回滚新增是不支持的
//下面的语句是等价于  liquibase rollback-to-date  yyyy-MM-dd 00:00:00
liquibase rollback-to-date  yyyy-MM-dd
//具体的时间节点 -- 更建议加上详细的时间点上去
liquibase rollback-to-date  yyyy-MM-dd HH:mm:ss
```

**liquibase状态、数据库连接是否生效、pro证书是否有效**

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/262afa0e97c5372ae38b271d3073820a.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/61d0509ab042f4d60945938e59e61f2e.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/a10283c61e246f169a137b0533694562.png#pic_center)

* * *

   
 

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/11f444a1dda82689af4c6aa00d868721.png#pic_center)

**部署历史：liquibase history**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/60f6ebc8364db7c60f30947770b7cd09.png#pic_center)

   
**结构比对：liquibase diff**

```properties
changeLogFile: changelog.xml
driver: com.mysql.cj.jdbc.Driver
classpath: G:/Maven/repository/mysql/mysql-connector-java/8.0.29/mysql-connector-java-8.0.29.jar
liquibase.hub.mode=off
# 数据库名
includeSchema=false

includeCatalog=false

# 不使用收费命令，这个配置可以不用设置哦 == 如数据库回滚操作就是收费的
liquibaseProLicenseKey=ABwwGgQUOxlA3aIJheBLWs6hMt67/uF460QCAgQAaXEr2Xr4ybHQcJ2HAD5XCXfdr96miPZiaZj54VwMs5uo5Pvk8IVP7dB7Du3ig7qj3OsF0NrGk/kyjmKK6oFG8CEWxtDh0sQ0zJVcf0AffvUftK019nl9p2qi+hfJgEl00OLQSqdCXT2J562QtNAzmsVE8ubg5SmK6+oiLlODnYx++jPjQ98o4aRbvOygNrTAoIFBot8Gf1kmcD5IS9p/6QpoIGw/8l9EM/gyoDY/euMRAVGg2OWVqKhFBD6XLXxgF2SL5d8LhvvBpGfP00RWWtqMxD+8ukuh/mLcS5+w0ERH0Do6Y0Y3H4C2tGpngULv9iqoVfz9idLozyNQpMWgLwAZttL5S7Tguy5CTtFzd5Dm8Pp+0A6e6XEAeFiwE+OPr54KcQeMOy6dSHWtgE6d4ktlX84q4JS15yTPyoFFHiClndPSlV5inj4GPN3wjntGL5fVlJBldO+XeAt2PDGTKlGHpHR3MoZ/YcRrhL/rEMWFBi6HE4mvp5dkIj3vE4wQoj7roA6hiquxwmzfDcwpBIBpnVFZqPoD2MTS0CqJLkJkLU9azQxZfDtp1ZAn/r/RsnmgbDJTDE10TT5/Tj2EyO9eCf1KRR/CjLGywftpJX0x6rlsDrAfZtDJ7ZETld72RR8XWmkuIkPInISYhdDSaCGu9s0BS4rB



# 目标数据库 == 部署SQL会在这里运行
url: jdbc:mysql://localhost:3306/lrc_blog_test4?useSSL=false&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
username: root
password: root

# 源数据库
referenceUrl: jdbc:mysql://localhost:3306/lrc_blog?useSSL=false&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
referenceUsername: root
referencePassword: root
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/18dc376d512041bdec9bc11f6684f2d0.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/709063be7af36105f5d55b59fbd0dd4c.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/4852f74e2c5f5c956aca0806b7df566b.png#pic_center)

###### 收费

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/bfdd1ea2e9fb0ba836489226b26c6868.png#pic_center)

```properties
# 想删除数据库中article_category表   --changeset-path基于什么文件进行回滚
# 如果是<sql>节点类型，则不能回滚
# 如果是<createTable>类型的节点，非具体SQL才能回滚
liquibase rollback-one-changeset-sql --changeset-author="Administrator (generated)" --changeset-id="1656816165512-3" --changeset-path=changelog.xml
```

   
**可惜此条命令是收费功能，需要使用liquibase pro才行**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/a06930bb8ee73c9b6ae684b7954fb784.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/105b20bb5f4309cd9cbabe83cd08cee0.png#pic_center)

**配置证书后运行**

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/d096880a842dbd855e8406241013de61.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/6eb0da6401b115fa536ecc74b69fab59.png#pic_center)

* * *

   
   
   
 

```java
//回滚某次的部署的话  ==  真正实行的SQL语句查看
liquibase rollback-one-update-sql --deployment-id=6835018522

//真正的通过liquibase执行回滚-不考虑后果强制执行 == 将上述的SQL语句结果真正运行到数据库中
liquibase rollback-one-update --deployment-id=6835018522 --force
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b62cdae6ef0f1be3dd2417191307f973.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b2bfabdb819f9b76cf3717d68199c26a.png#pic_center)

###### 使用

###### generate-changelog- 配置文件 \- liquibase.properties

> **generate-changelog官网文档：** https://docs.liquibase.com/commands/snapshot/generate-changelog.html?Highlight=generate-changelog  
>    
> **liquibase.properties官网文档：** https://docs.liquibase.com/concepts/connections/creating-config-properties.html

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/6554eb60309ae79efb3cd407b36095cf.png#pic_center)

**liquibase.properties - 数据库相关的文件配置**

```properties
# 支持生成changelog.xml、changelog.json、changelog.yml，changelog.sql，直接改后缀即可、liquibase自动会识别将要生成额类型
changeLogFile: changelog.xml
driver: com.mysql.cj.jdbc.Driver
url: jdbc:mysql://localhost:3306/lrc_blog_test?useSSL=false&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
username: root
password: root
classpath: G:/Maven/repository/mysql/mysql-connector-java/8.0.29/mysql-connector-java-8.0.29.jar
```

**开始生成Liquibase管理的changlog.xml文件**

```java
//执行此命令的前提是必须要有前面的liquibase.properties数据库相关的信息  == 生成的changelog.xml内容会基于数据库的表信息生成一份（用于记录备份原始表结构之类的），数据库没有表则是空信息
liquibase generate-changelog
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/9d6e770773a90add20ba5dc64df9f532.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/8453e1022f34001c1442e5759e30a1af.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/dd30b07f050466653a4c4a2095d86cc0.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/f641515af93268861770b84929705e0b.png#pic_center)

###### update - 将变更表变化内容真正作用于数据库中

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/8c15bb58224c1d8330ccef09d1fc45f6.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/33fc7b302cc8ed6b1c15a891deade998.png#pic_center)

###### update-sql - 仅用于生成真正的 SQL语句

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/787190f93672d481becd42fbe62672ea.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b95f7dce8b8bcd919b76a0bc5e50a248.png#pic_center)

###### db-doc - 数据库文档生成

> **官方文档：** https://docs.liquibase.com/commands/docs/db-doc.html

**文档生成**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/afdac654c5fc5178026259bfaa5873ea.png#pic_center)

**nginx指定db-doc目录**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/f64f08ead721c016dd92a9791fb09650.png#pic_center)

**浏览器查看-文档内容**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/e2cf9b87c011f5a47cd33873ee41f552.png#pic_center)

###### lock - 锁，liquibase同一时间仅能一个用户去变更数据库结构

> **原理：** 表DATABASECHANGELOGLOCK

```java
//显示数据库是否有锁
liquibase list-locks

//释放锁
liquibase release-locks
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/f30268c9dfe8eb6d950d3fe57bb4bb6d.png#pic_center)

###### snapshot - 记录某时刻的数据库结构快照

> **官方文档：** https://docs.liquibase.com/commands/snapshot/snapshot.html

```java
//支持三种格式输出：--snapshot-format=text、json、yml
liquibase --outputFile=snapshot.yml  snapshot --snapshot-format=yml
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/40dce9e71df085fa99b591c57637560b.png#pic_center)

###### diff - 两个数据库之间表结构比对工具

> **官方文档：** https://docs.liquibase.com/commands/diff/diff.html

```java
//将比对的内容信息输出到diff.txt文件中
liquibase diff  --output-file=diff.txt
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/a8e6790f74f0312f38be154bff9868d4.png#pic_center)

###### diff-changelog - 生成一个与源库结构之间表结构差异的changelog文件

> \*\*官方文档：\*\*https://docs.liquibase.com/commands/diff/diff-changelog.html

```java
//生成的文件，表示当前目标数据库在源库表结构相差的东西
liquibase diff-changelog --changelog-file=diffChangelog.xml


//使用上面生成的changlog文件，将缺失的表结构更新到目标数据库中
liquibase update --changelog-file=diffChangelog.xml
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/118f3e6e1c73d6b31be57a838f3cbc92.png#pic_center)

###### rollback-count、rollback-count-sql - 回滚某个changelog文件最新部署的某N条变更,以及查看待回滚的SQL

> **官网：** https://docs.liquibase.com/commands/rollback/rollback-count.html  
>    
> **注意：** 只能回滚新增，即changelog原先定义的且已经部署的是create xx，可以使用liquibase的回滚功能，即直接liquibase是删对象即可，如果你回滚删除，liquibase是不支持的。

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/874a4c7df8b094986898e4d40a955cf2.png#pic_center)

###### rollback-to-date、 rollback-to-date-sql - 回滚某个changelog文件最新部署到某天日期的结构，以及查看待回滚的SQL

> **官网：** https://docs.liquibase.com/commands/rollback/rollback-count.html  
>    
> **注意：** 只能回滚新增，即changelog原先定义的且已经部署的是create xx，可以使用liquibase的回滚功能，即直接liquibase直接删即可，如果你回滚删除，liquibase是不支持的。

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/8ca288988f28a0aff56de05da5546fc8.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/861d76a87ff3a8c868d25a32fa4d8116.png#pic_center)

##### Java

###### SpringBoot

> **文档：** https://docs.liquibase.com/tools-integrations/springboot/using-springboot-with-maven.html

**依赖**

```xml
<!-- https://mvnrepository.com/artifact/org.liquibase/liquibase-core -->
<dependency>
   <groupId>org.liquibase</groupId>
   <artifactId>liquibase-core</artifactId>
   <version>4.12.0</version>
</dependency>
```

**配置文件application.yml**

```yml
spring:
  liquibase:
    enabled: true
    change-log: classpath:/db/changelog/db.changelog-master.xml

  datasource:
    username: root
    password: root
    url: jdbc:mysql://localhost:3306/lrc_blog_test?useSSL=false&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
    driver-class-name: com.mysql.cj.jdbc.Driver
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/fe8c2ac19f77a7cff107bfb2c2927c27.png#pic_center)

**db.changelog-master.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">

    <includeAll path="change" relativeToChangelogFile="true" errorIfMissingOrEmpty="false" ></includeAll>

</databaseChangeLog>
```

   
**v1.20220702xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">


    <changeSet id="1" author="LinRuChang" >
        <preConditions onFail="CONTINUE" onError="CONTINUE" onFailMessage="test_table表已存在" onErrorMessage="执行1:LinRuChang的前置条件过程中发生异常">
            <not>
                <tableExists tableName="test_table"></tableExists>
            </not>
        </preConditions>
        <comment>创建表test_table</comment>
        <sql>
            CREATE TABLE `test_table`
            (
                `id`          char(32) CHARACTER SET utf8 COLLATE utf8_bin        NOT NULL COMMENT '主键',
                `name`        varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL COMMENT '角色名',
                PRIMARY KEY (`id`) USING BTREE
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin COMMENT='liquibase测试表'
        </sql>
    </changeSet>


    <changeSet id="3" author="LinRuChang" >
        <preConditions onFail="CONTINUE" onError="CONTINUE" onFailMessage="test_table3表已存在" onErrorMessage="执行3:LinRuChang的前置条件过程中发生异常">
            <not>
                <tableExists tableName="test_table3"></tableExists>
            </not>
        </preConditions>
        <comment>创建表test_table3</comment>
        <sql>
            CREATE TABLE `test_table3`
            (
                `id`          char(32) CHARACTER SET utf8 COLLATE utf8_bin        NOT NULL COMMENT '主键',
                `name`        varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL COMMENT '角色名',
                PRIMARY KEY (`id`) USING BTREE
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin COMMENT='liquibase测试表'
        </sql>
    </changeSet>


    <changeSet author="Administrator (generated)" id="1656816165512-1">
        <preConditions onFail="CONTINUE" onError="CONTINUE" onFailMessage="article表已存在" onErrorMessage="执行1:LinRuChang的前置条件过程中发生异常">
            <not>
                <tableExists tableName="article2"></tableExists>
            </not>
        </preConditions>
        <comment>创建表article2</comment>
        <createTable remarks="文章表" tableName="article2">
            <column name="id" remarks="主键id" type="CHAR(32)">
                <constraints nullable="false" primaryKey="true"/>
            </column>
            <column name="status" remarks="文章状态；-1违规 0草稿 1发布且公开  2发布且私密" type="VARCHAR(255)"/>
            <column name="title" remarks="文章标题" type="VARCHAR(100)"/>
            <column defaultValue="1" name="type" remarks="文章内容类型：1富文本 2Markdown 3留空" type="VARCHAR(255)"/>
            <column name="content" remarks="文章内容" type="TEXT"/>
            <column name="abbreviation_content" remarks="缩略文章，最大200字符，从content抽出的纯文本内容" type="VARCHAR(255)"/>
            <column name="img_url" remarks="列表文章的图片显示 - 如果指定则使用指定的图片（功能未做），没有指定则使用文章第一张图片，在没有则使用文章中有图标则使用目录分裂的图片" type="VARCHAR(1000)"/>
            <column name="img_urls" remarks="文章内部图片 - 七彩牛CDN" type="VARCHAR(15000)"/>
            <column name="check_num" remarks="文章被查看次数" type="INT"/>
            <column name="like_num" remarks="当前文章被点赞数" type="INT"/>
            <column name="not_like_num" remarks="当前文章不喜欢数" type="INT"/>
            <column name="create_time" remarks="文章创建时间 - 格式 - yyyyMMddHHmmss" type="CHAR(30)">
                <constraints nullable="false"/>
            </column>
            <column name="create_by" remarks="创建者 - 冗余字段 - user表的nickName" type="VARCHAR(255)"/>
            <column name="update_time" remarks="记录更新时间 - 格式 - yyyyMMddHHmmss" type="CHAR(30)">
                <constraints nullable="false"/>
            </column>
            <column defaultValueBoolean="false" name="is_del" remarks="该记录是否被逻辑删除：0未删除 1逻辑删除" type="BIT(1)">
                <constraints nullable="false"/>
            </column>
            <column defaultValueBoolean="false" name="is_violation" remarks="文章是否违规：0未违规 1违规 - 违规不可显示" type="BIT(1)">
                <constraints nullable="false"/>
            </column>
            <column defaultValueNumeric="0" name="version" remarks="乐观锁(记录的被修改数)" type="INT"/>
        </createTable>
    </changeSet>

</databaseChangeLog>
```

   
**v1.20220703.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">


    <changeSet id="2" author="LinRuChang"  >
        <preConditions onFail="CONTINUE" onError="CONTINUE" onFailMessage="test_table表已存在2" onErrorMessage="执行1:LinRuChang的前置条件过程中发生异常">
            <not>
                <tableExists tableName="test_table2"></tableExists>
            </not>
        </preConditions>
        <comment>创建表test_table2</comment>
        <sql>
            CREATE TABLE `test_table2`
            (
                `id`          char(32) CHARACTER SET utf8 COLLATE utf8_bin        NOT NULL COMMENT '主键',
                `name`        varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL COMMENT '角色名',
                PRIMARY KEY (`id`) USING BTREE
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin COMMENT='liquibase测试表'
        </sql>
    </changeSet>
</databaseChangeLog>
```

```java
//直接启动springBoot程序即可，liquibase会自动运行，准备修改数据库的表结构
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/ccd9b67c1c9fbd4f6c22b01a9ab7dcf9.png#pic_center)

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/9b1903109d30d0cdfbd585a398ff9cd6.png#pic_center)

#### 内置表-只要运行则自动生成两个表用来记录liquibase的运行情况

> **背景：** 部署更改时，Liquibase 会在数据库中创建两个表：DATABASECHANGELOG 和 DATABASECHANGELOGLOCK  
>    
> **变更执行顺序：** 按节点在文件内容中编辑顺序执行，而不是由id+author+filename顺序执行  
>    
> **DATABASECHANGELOG表介绍：** https://docs.liquibase.com/concepts/tracking-tables/databasechangelog-table.html  
>    
> **DATABASECHANGELOGLOCK表介绍：** https://docs.liquibase.com/concepts/tracking-tables/databasechangeloglock-table.html

   
**变更的唯一标识组成：** author + id + 当前changeset节点所在的文件名  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/7a557738ad1e800c229b9a69e684de6f.png#pic_center)

   
**databasechangelog：EXECTYPE是EXECUTED下次变更则不在运行此个changset节点内容**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/1b570dffaac709ddae73e694d5e641f7.png#pic_center)

**databasechangeloglock：仅能有一个用户进行变更表结构操作，如果另一个用户也同时启动项目它则需要等待前面用户执行完才能继续部署触发变更操作==即LOCKED=1表明已经有人在触发变更操作，需要等到它变至为0，或手动修改为0才能触发另一个用户触发变更**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/58361c0a89d3c29fff31c6e91c998a97.png#pic_center)

#### databaseChangeLog文件语法

##### XML

> **所有XML节点介绍官方文档：** https://docs.liquibase.com/change-types/home.html

###### 最简单Demo

**v1.20220702.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">
    <changeSet id="1" author="LinRuChang">
        <preConditions onFail="CONTINUE">
            <not>
                <tableExists tableName="test_table"></tableExists>
            </not>
        </preConditions>
        <sql>
            CREATE TABLE `test_table`
            (
                `id`          char(32) CHARACTER SET utf8 COLLATE utf8_bin        NOT NULL COMMENT '主键',
                `name`        varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL COMMENT '角色名',
                `create_time` char(30) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '用户创建时间 - 格式 - yyyyMMddHHmmss',
                `update_time` char(30) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL COMMENT '记录更新时间 - 格式 - yyyyMMddHHmmss',
                `is_del`      tinyint(1) NOT NULL DEFAULT '0' COMMENT '该记录是否被逻辑删除：0未删除 1逻辑删除',
                `version`     int(8) DEFAULT '0' COMMENT '乐观锁(记录的被修改数)',
                PRIMARY KEY (`id`) USING BTREE
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin COMMENT='liquibase测试表'
        </sql>
    </changeSet>
</databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">
```

   
 

**db.changelog-master.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">

    <include file="change/v1.20220702.xml" relativeToChangelogFile="true"></include>

</databaseChangeLog>
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/0f7d72d55b48b7a806484eea1c1c277a.png#pic_center)

###### changeSet - 执行的变更节点

> 官方：一个变更建议使用一个changgeset，不要多个变更放在一个节点上

   
**changeSet支持的属性**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/b3afe33ebaf9aefd36e03a5b5da8b733.png#pic_center)

###### Preconditions-先决条件

> **作用：** 执行SQL变更操作前的判断，如果不符合（先决条件false）则报错即项目启动失败（默认），我一般设置成先决条件为false都会跳过当前这个变更操作  
>    
> **官方文档：** https://docs.liquibase.com/concepts/changelogs/preconditions.html

###### preConditions的属性

preConditions属性

onFail：先决条件得到的结果是false的情况下的处理方案

onError：先决条件执行的过程中发生异常情况下的处理方案

onFailMessage：先决条件为false时的日志信息

onErrorMessage：先决条件发生异常时的日志信息

onSqlOutput：这玩意看文档没看懂是干嘛的

默认值

建议都设置成这个

onFail的属性值：校验是false的情况

HALT：暂停整个更改日志的执行，项目直接抛出异常导致项目启动失败

CONTINUE：跳过变更集。下次更新时将再次尝试执行变更集。下次启动项目会尝试继续执行该changeSet节点

MARK\_RAN：跳过变更集，但将其标记为已执行，下次启动项目不在执行该changeSet节点

WARN：发送警告并继续正常执行变更集，即是校验失败也继续执行changeSet节点中定义的SQL语句，依然可能会导致启动失败，如创表语句必失败，但修改表结构可能不会失败

默认值

建议都设置成这个

onError的属性值：校验语句发生异常的时候

HALT：暂停整个更改日志的执行，项目直接抛出异常导致项目启动失败

CONTINUE：跳过变更集。下次更新时将再次尝试执行变更集。下次启动项目会尝试继续执行该changeSet节点

MARK\_RAN：跳过变更集，但将其标记为已执行，下次启动项目不在执行该changeSet节点

WARN：发送警告并继续正常执行变更集，即是校验失败也继续执行changeSet节点中定义的SQL语句，依然可能会导致启动失败，如创表语句必失败，但修改表结构可能不会失败

###### 案例讲解

```xml
<?xml version="1.0" encoding="UTF-8"?>
<databaseChangeLog
        xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:ext="http://www.liquibase.org/xml/ns/dbchangelog-ext"
        xmlns:pro="http://www.liquibase.org/xml/ns/pro"
        xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog
		http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-latest.xsd
		http://www.liquibase.org/xml/ns/dbchangelog-ext http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-ext.xsd
		http://www.liquibase.org/xml/ns/pro http://www.liquibase.org/xml/ns/pro/liquibase-pro-latest.xsd">
    
    <changeSet id="1" author="LinRuChang">
		
		<!--如果test_table不存在则执行下面的sql节点的sql语句，如果存在，onFail=HALT默认即直接抛出异常终止项目，所以我改成onFail="CONTINUE"跳过当前这个changeSet节点，继续执行其他节点 -->
        <preConditions onFail="CONTINUE" onError="CONTINUE" onFailMessage="test_table表已存在" onErrorMessage="执行1:LinRuChang的前置条件过程中发生异常">
            <not>
                <tableExists tableName="test_table"></tableExists>
            </not>
        </preConditions>
        <sql>
            CREATE TABLE `test_table`
            (
                `id`          char(32) CHARACTER SET utf8 COLLATE utf8_bin        NOT NULL COMMENT '主键',
                `name`        varchar(255) CHARACTER SET utf8 COLLATE utf8_bin DEFAULT NULL COMMENT '角色名',
                PRIMARY KEY (`id`) USING BTREE
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin COMMENT='liquibase测试表'
        </sql>
    </changeSet>
    
</databaseChangeLog>
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/442e542c0e104b476f091a193af0a90f.png#pic_center)

###### include、includeAll-databaseChangeLog文件的囊括，更细化的管理数据库变更

> **include官网介绍：** https://docs.liquibase.com/concepts/changelogs/attributes/include.html  
>    
> **includeall官网介绍：** https://docs.liquibase.com/concepts/changelogs/attributes/includeall.html  
>    
> **此两个节点属性作用，请参考源码：** liquibase.changelog.DatabaseChangeLog#handleChildNode

节点

include：某个databaseChangeLog具体的文件路径

includeAll：某个目录下的所有databaseChangeLog文件

**include所有属性**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/4b11e3f8123d196d52280f06fc721f78.png#pic_center)

**includeAll所有属性**  
![在这里插入图片描述](https://i-blog.csdnimg.cn/blog_migrate/9ce3f07cad65b8164058c9ea12773ac6.png#pic_center)

仅include

仅include

仅include

仅includeAll

仅include

仅include

仅include

仅includeAll

仅includeAll

仅includeAll

属性

id：databaseChangeLog的ID

author：databaseChangeLog的作者

file：需要引入的databaseChangeLog文件、目录地址

path：需要引入的databaseChangeLog文件所在的目录地址==会囊括此目录以及子目录里面所有的atabaseChangeLog文件

relativeToChangelogFile：true则file的路径是以当前文件的相对路径为准，false（默认）以classpath路径为准

context：

labels：

ignore：

created：

errorIfMissingOrEmpty：true如果扫到目录没任何databaseChangeLog的文件则抛出异常，导致项目启动失败，false则不抛出异常直接忽略这种情况，项目启动成功

resourceComparator：Comparator的实现类，入参是基于classpath的databaseChangeLog文件路径字符串，用于排序优先加载databaseChangeLog文件而已,默认是liquibase.changelog.DatabaseChangeLog#getStandardChangeLogComparator

filter：实现liquibase.changelog.IncludeAllFilter接口，填实现类的全限定名进去，形参是基于classpath的databaseChangeLog文件路径

本文转自 <https://blog.csdn.net/weixin_39651356/article/details/125709175>，如有侵权，请联系删除。