Welcome to the Merchants-Guide-to-the-Galaxy wiki!
这里当作博客记录一些学习的笔记
## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQ
## # ## 解决了数据库日期存储datetime造成差异的问题。
在java new Date()之后精确到了毫秒，存储datetime会造成误差。所以解决方式是.getTime()方法获得Long型或者timestamp时间戳。
实践中使用Long型解决了问题。
## # ## -------------------------------------------------------------------------------
## 几种MQ产品说明：

ZeroMQ : 扩展性好，开发比较灵活，采用C语言实现，实际上他只是一个socket库的重新封装，如果我们做为消息队列使用，需要开发大量的代码

RabbitMQ: 结合erlang语言本身的并发优势，性能较好，但是不利于做二次开发和维护

ActiveMQ: 历史悠久的开源项目，已经在很多产品中得到应用，实现了JMS1.1规范，可以和spring-jms轻松融合，实现了多种协议，不够轻巧（源代码比RocketMQ多）.，支持持久化到数据库，对队列数较多的情况支持不好，不过我们的项目中并不会建很多的队列.

Redis: 做为一个基于内存的K-V数据库，其提供了消息订阅的服务，可以当作MQ来使用，目前应用案例较少，且不方便扩展

RocketMQ: 阿里巴巴的MQ中间件，在其多个产品下使用，并能够撑住双十一的大流量，他并没有实现JMS规范，使用起来很简单。部署由一个 命名服务（nameserver）和一个代理（broker）组成，nameserver和broker以及producer都支持集群，队列的容量受机器硬盘的限制，队列满后可以支持持久化到硬盘（也可以自己适配代码，将其持久化到NOSQL数据库中），队列满后会影响吞吐量，可以采用主备来保证稳定性，支持回溯消费，可以在broker端进行消息过滤.
## # ## -------------------------------------------------------------------------------
## 到底什么时候该使用MQ？https://blog.csdn.net/xybelieve1990/article/details/70313216
消息队列使用的四种场景介绍https://blog.csdn.net/seven__________7/article/details/70225830
## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## 解决了sql多表查询后统一入一张表的问题
情景是3种流水账单，转账，充值，返利最终合并一张表显示流水
解决方案 先用as统一列名 再union到一起
(select toId,fromId,commission as amount,time,1 as type from commissionhistory where toId=3)
UNION(select userId as toId,userId as fromId,topupAmount as amount,time,2 as type from topuphistory where userId=3)
UNION(select toId,fromId,amount,time,3 as type from transferhistory where toId=3) ORDER BY time DESC

## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## 解决了sql多表查询后添加额外一个查询结果和数据库中没有的列元素
解决方案 select 之后添加2 as type ，2为type列名的值
![数据库结果如图](http://imgsrc.baidu.com/forum/pic/item/315fb32ac65c103830686ea6be119313b07e8954.jpg)

## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## 解决了redis主从同步及哨兵集群 ,主从机握手失败要bind外网ip https://blog.csdn.net/yypzye/article/details/52281282
slaveof xxx port 6379
masterauth mypwd
requirepass mypwd等
sentinel的配置和启动，先是redis-server 先来redis-cli 最后--sentinel
## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## cmd 命令有先后顺序问题，设置变量要写在前面
## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## 解决了zookeeper集群的搭建
安装zookeeper，修改zkEnv.cmd里的javapath
修改zkserver里的set ZOOCFG=..\conf\zoo1.cfg
修改conf里的
dataDir=D:/zookeeper/data/1
# the port at which the clients will connect
clientPort=2181

server.1=127.0.0.1:2887:3887
server.2=127.0.0.1:2888:3888
server.3=127.0.0.1:2889:3889
data目录下的1，2，3，分别配置myid里写入1，2，3
然后启动server cli create节点 get等操作
## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## 解决了SPRINGBOOT 2.0整合redis mybatis mysql
https://blog.csdn.net/Winter_chen001/article/details/80010967
## # ## -------------------------------------------------------------------------------QQQQQQQQQQQQQQQQQQQQ
## 解决了kafka原生 zookeeper搭建和自带zookeeper搭建