SASL是一种可插拔的服务器-客户端实现认证服务的框架
SASL的主要认证机制在RFC翻译中有所提及
虽然SASL的机制有这么多，但是并不是每个实现了SASL框架的协议都实现了所有机制
主要使用的有GSS-API，DIGEST-MD5，EXTERNAL等
下面来看看实现了SASL框架的协议和框架有哪些
## XMPP协议
[XMPP介绍](http://www.cnblogs.com/hanyonglu/archive/2012/03/04/2378956.html)
## LDAP协议
## Zookeeper框架
Zookeeper是一个分布式的网站框架，是hadoop的一个子项目，用来管理分布式系统中的小文件
在Zookeeper的配置中会设计到SASL认证

## Postfix服务器(?)
Postfix服务器是一个高效的邮件服务器
采用SASL来认证
