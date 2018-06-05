                      Welcome to the Fergus's  wiki!

# php
###  初级
* error_reporting是什么？有几种类型？怎么关闭？
     *  错误级别
     *  E_ERROR E_WARNING E_PARSE
* 连接mysql的方法
     * mysql mysqli pdo

###  中级
* 面向对象的三大特性？五大原则 （可分别解释下）
    * 封装 继承  多态
    * 开放封闭（ocp）
    * 替换原则（LSP）
    * 单一职责
    * 依赖倒置
    * 借口隔离
* 类的加载方式
     * 手动
     * __autoload
     * spl_autoload_register
* php-fpm是什么？用处
    * fastcgi的进程管理器,分配和回收进程
    
    ####  常见的配置项
       log_level  alert error notice
       pm = static(dynamic)
       pm.max_children
       pm.start_servers=20 (服务启动时的子进程数)
       slow_log= log/aaa.slow
       request_slowlog_timeout = 1s

### 高级：
* ？？是什么，php7比5.6性能提升了两倍，为什么
   * 空结合操作符，相当于三元运算符
   * 比如：phpng，新的引擎
   * 新设计的ZVAL，数组的内存占用量比5少了一倍左右。
   * 新设计的hashtable

* php生成opcode的过程，怎么优化
   * 脚本->词法分析->语法分析->opcode
   * opcache进行opcode的缓存，少了编译的过程

* COW（写时复制）是什么？好处？
   * 如果通过赋值的方式赋值给变量时不会申请新内存来存放新变量所保存的值，而是简单的通过一个计数器来共用内存，只有在其中的一个引用指向变量的值发生变化时才申请新空间来保存值内容以减少对内存的占用
   * 好处： 优化内存使用

* 内存管理手段？
    * 引用计数器  也作为gc(可增加gc的环节)

# linux：

* 当前系统平均负载 
  *      w uptime
* 文件行数
  *      wc -l
*  查看某个进程信息
    * cat /proc/#进程号
* vi的使用
    * 删除当前行  dd
    * 删除全部 dG
    * 第二行到第五行行首加上注释   2,5 s/^/#/g
* docker的使用
    * docker inspect/start/stop/pull
* 系统监控
    * top
    * iostat
    * docker的： 
        * docker stats
        * Cadvisor prometheus 

# mysql
### 初级：
* 长连接、短连接
   * 短：每次请求重新连接
   * 长：保持连接socket
2、 哪几种引擎，各自锁定方式
    * memory、myisam  表锁 
     * innodb、NDBCluster  行锁 会出现死锁  
   *  BerkeleyDB  页锁   会出现死锁
### 中级：
* 事物的ACID是什么
    *  A：Atomicity，原子性
    * C：Consistency, 一致性
    *   I: Isolation, 隔离性, 一个事务的所有修改操作在提交之前对其它事务是不可见                       
     * D：Durability, 持久性, 一旦事务得到提交，其所做的修改会永久有效 

* 隔离级别 
   *  未提交读(Read Uncommitted)：允许脏读，也就是可能读取到其他会话中未提交事务修改的数据
   *  提交读(Read Committed)：只能读取到已经提交的数据。Oracle等多数数据库默认都是该级别 (不重复读)
   *  可重复读(Repeated Read)：可重复读。在同一个事务内的查询都是事务开始时刻一致的，InnoDB默认级别。
    * 在SQL标准中，该隔离级别消除了不可重复读，但是还存在幻象读
   *  串行读(Serializable)：完全串行化的读，每次读都需要获得表级共享锁，读写相互都会阻塞
       
     脏读：读取到了未提交的数据
     幻读：两次读到了不一样的数据

### 高级：
* mysql的主从复制原理
    * 主记录binlog，发给从，从接收并执行（中级）
    * 主开启一个io线程按顺序记录binlog，接收到从的请求后发给从，从上一个io线程获取relay-log，另一个sql线程负责执行。（高级）    
 * 复制类型
    * row   行
     * state  语句
    * mixed  混合 
*  5.6.5之后的复制新特性
  *  基于GTID的复制 新的复制机制，更加高效（原理略）


# mongodb:
### 初级：
* 一些常用命令
  *  db.test.insert() db.test.update()
   * show dbs（查看已有的库名及占用）

* 特点
   *  面向文档、高性能、高可用、易扩展、丰富查询条件

### 中级：
* write concern是什么？好处
  *  写关注，数据库写操作返回信息的保证级别，如下：
   * Unacknowledged   mongodb立即返回，并处理写--->忽略错误，性能最好，可靠最差
   * Acknowledged    mongod确认写操作，并且在内存视图上完成数据改变。它允许客户端捕获网络，重复键等其它错误
   * Journaled  写操作在写入内存之后，还会写到journal文件中，提高可靠性
   * Replica Acknowledged  只有Secondary从Primary完成了复制之后，getLastError()的结果才会返回，用于复制集

* readconcern是什么？和readpreference的区别
    *  readconcern:  决定读数据时，读到什么样的效果
       *   local：读取任意数据，默认配置
        *  majority:只能读取成功写入到大多数节点的数据
    * readPreference 可设置复制集中读从哪取，读写分离。默认从primary读写。
      * primary：默认模式
          *  primaryPreferred  大多数主，若主不可用到从`
         * secondary：从节点读`
         * secondary：首选从，大多数在从。`
         * nearest： 最近节点。`

### 高级：
* 复制集的原理
   *  Primary节点写入数据，Secondary通过读取Primary的oplog得到复制信息，开始复制数据并且将复制信息写入到自己的oplog
   *  最少一个主、一个从、一个仲裁节点
   *  查看复制集情况：
        * db.printSlaveReplicationInf()  
        *  rs.status()

# 综合部分
* mysql的分布式方案
  * 类似codis的proxy方案  ，比如atlas做读写分离
  * Gelera 的方案，主crash的时候，采用paxos算法自动选举新的主，别的为从。
  * mysql自身的cluster。
* 分布式数据库下的事务
   * 消息队列  （需要注意各个消息的状态存储、切换、回滚）
   * 二次提交的方式 XA
      * Two Phase Commitment Protocol
      * 两步  
           *  prepare
           * commit/rollback
* 分布式系统的监控方式
   *  非docker  
     * 系统级别  开源插件 zabbix  nagios 配合shell 脚本
     *  进程级别  shell自己监控
  * docker
    * kubernetes  (可适当深入)
       * 是用于自动部署、扩展和管理容器化（containerized）应用程序的开源系统.
    * prometheus (单机）
* 算法方面
   * kmp算法
   * paxos 算法
