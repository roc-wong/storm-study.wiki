## 对Zookeeper的使用

KafkaSpout的配置中有两个地方可以用到Zookeeper

* 用Zookeeper来记录KafkaSpout的处理进度，在topology重新提交或者task重启后继续之前的处理进度。在SpoutConfig中的zkServers, zkPort和zkRoot与此相关。如果zkServer和zkPort没有设置，那么KafkaSpout会使用Storm集群所用的Zookeeper记录这些信息。

* 用Zookeeper来获取Kafka中一个topic的所有partition，和每个partition的leader。这需要实现BrokerHosts的子类ZkHosts.但是，这个Zookeepr是可选的。如果使用BrokerHosts的另一个子类StaticHosts,把partition和leader的对应关系硬编码，则不需要Zookeeper来提供此功能。KafkaSpout会从Kafka集群使用的Zookeeper中提取partition和leader的对应关系。而且：
    * 如果使用StatisHosts，那么KafkaSpout会使用StaticCoordinator，这个coordinator不能响应partition leader的变化。
    * 如果使用ZkHosts，那么KafkaSpout会使用ZkCoordinator, 当其refresh()方法被调用后，这个cooridnator会检查发生leader变更的partition，并为之生成新的PartitionManager.从而能够在leader变更后，继续读取消息。

KafkaSpout分析参考：

1. [Kafka spout分析][1]
2. [Kafka spout浅析][2]
3. [Apache Kafka 集成][3]

 [1]: https://www.cnblogs.com/devos/p/4335302.html 
 [2]: https://blog.csdn.net/qq_26562641/article/details/56012498
 [3]: http://cwiki.apachecn.org/pages/viewpage.action?pageId=2884700

