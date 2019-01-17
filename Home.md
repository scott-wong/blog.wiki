### 记录回归开发一线的感受、想法碎片、收获。
    参与了两次内部创业，期间工作也转向技术管理，偏甲方，因为各种因素两三年没写过代码了，现在重新回归以前的公司做回乙方，感觉踏实了一些。现在作为某机场项目技术经理，负责完成了整体技术选型和方案设计，感慨技术迭代更新还是很快的。前后端分离已经成为共识，只是目前公司前端nodejs渲染还没怎么推广。响应式编程、流式计算是趋势，只是目前企业级开发还没考虑引入。
    后端选型如下：
类型	选型	许可证
开发规范	Alibaba Java Coding Guidelines	Apache License 2.0
JDK版本	OpenJDK 1.8.0	GNU General Public License v2.0
开发框架	Spring Boot 2.0	Apache License 2.0
服务网关	Proxy Gateway	MIT License
远程服务调用	OpenFeign	Apache License 2.0
数据库	Oracle 12.2.0.1	标准版with RAC
持久层框架	MyBatis 3.4	Apache License 2.0
数据库连接池	druid 1.1.11	Apache License 2.0
分布式缓存	Redis 5.0.3	BSD 3-Clause "New" or "Revised" License
自动化部署	Jenkins	MIT License
分布式任务调度	xxl-job 2.0.1	GNU General Public License v3.0
安全框架	Shiro 1.4.0	Apache License 2.0
消息中间件	Kafka 2.0.1	Apache License 2.0
分布式协调服务	ZooKeeper 3.4.13	Apache License 2.0
分布式文件存储	FastDFS 5.12	GNU General Public License v3.0
日志平台	Elastic Stack 6.5	Elastic License
数据库设计工具	PDMan	ISC License
Java集成开发环境	IDEA Community	Apache License 2.0
监控系统	Prometheus+Grafana	Apache License 2.0

    分布式缓存曾考虑引入ignite，国内用的不多，苏宁用于对账系统，号称处理十亿级数据。类似内存数据库Gemfire，12306在用(2T内存热数据)，对应开源版本Geode。最终没选用的原因是公司某项目上线ignite后稳定性有问题，开源中国也有人反映无法做到7*24小时。最终考虑项目对缓存的需求不复杂，还是乖乖用Redis。
    消息中间件考虑合作方使用Kafka，现在也是大热，RocketMQ新版支持事务消息，国内用的也不少。
    统一日志基本是ELK为主，计划系统日志Filebeat>Elasticsearch>Kibana，应用日志logback>kafka>es>kibana.

    前端框架采用蚂蚁金服的umi，封装了raact、webpack等，羡慕现在做前端的，工具多，也方便。
    
    未完，持续更新。。。