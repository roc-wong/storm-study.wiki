## NoClassDefFoundError: kafka/api/OffsetRequest

```
Exception in thread "main" java.lang.NoClassDefFoundError: kafka/api/OffsetRequest
at storm.kafka.KafkaConfig.<init>(KafkaConfig.java:43)
at storm.kafka.trident.TridentKafkaConfig.<init>(TridentKafkaConfig.java:30)
at spout.TestSpout.<clinit>(TestSpout.java:22)
at IOTTridentTopology.initializeTridentTopology(IOTTridentTopology.java:31)
at IOTTridentTopology.main(IOTTridentTopology.java:26)
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:601)
at com.intellij.rt.execution.application.AppMain.main(AppMain.java:144)
Caused by: java.lang.ClassNotFoundException: kafka.api.OffsetRequest
at java.net.URLClassLoader$1.run(URLClassLoader.java:366)
at java.net.URLClassLoader$1.run(URLClassLoader.java:355)
at java.security.AccessController.doPrivileged(Native Method)
at java.net.URLClassLoader.findClass(URLClassLoader.java:354)
at java.lang.ClassLoader.loadClass(ClassLoader.java:423)
at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:308)
at java.lang.ClassLoader.loadClass(ClassLoader.java:356)
... 10 more
```

**solution**

参考： [stackoverflow][1]
缺少kafka 依赖jar包导致，增加如下版本依赖：

```
<dependency>
        <groupId>org.apache.kafka</groupId>
        <artifactId>kafka_2.11</artifactId>
        <version>0.9.0.0</version>
        <exclusions>
            <exclusion>
                <groupId>org.apache.zookeeper</groupId>
                <artifactId>zookeeper</artifactId>
            </exclusion>
            <exclusion>
                <groupId>org.slf4j</groupId>
                <artifactId>slf4j-log4j12</artifactId>
            </exclusion>
            <exclusion>
                <groupId>log4j</groupId>
                <artifactId>log4j</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
```

## Storm-kafka: set startOffsetTime to kafka.api.OffsetRequest.LatestTime in apache Flux Yaml topology

**solution**

* 升级flux-core版本为`1.2.1`;
* 定义OffsetRequest component，如下：

```
  - id: "startingOffsetTime"
    className: "kafka.api.OffsetRequest"
    factory: "LatestTime"
```
* 在spoutConfig中引用

```
  - id: "spoutConfig"
    className: "org.apache.storm.kafka.SpoutConfig"
    constructorArgs:
      # brokerHosts
      - ref: "zkHosts"
      # topic
      - "${kafka.consumer.topics}"
      # zkRoot
      - "${kafka.zookeeper.zkRoot}"
      # id
      - "${kafka.consumer.progress.id}"
    properties:
      - name: "ignoreZkOffsets"
        value: false
      - name: "scheme"
        ref: "stringMultiSchemeWithTopic"
      - name: "zkServers"
        value: ${kafka.zookeeper.hosts}
      - name: "zkPort"
        value: ${kafka.zookeeper.port}
      - name: "startOffsetTime"
        ref: "startingOffsetTime"
```
* properties内容如下：

```
## ZkHosts
kafka.zookeeper.connect: 10.0.30.49:2181,10.0.30.50:2181,10.0.30.67:2181
kafka.zookeeper.hosts: ["10.0.30.49","10.0.30.50","10.0.30.67"]
kafka.zookeeper.port: 2181
kafka.zookeeper.paths: /kafka/brokers

## SpoutConfig
kafka.consumer.topics: roc_storm_kafka_test
kafka.zookeeper.zkRoot: /kafka-data/storm/kafka_spout
kafka.consumer.progress.id: storm_kafka_spout_roc
```

详细配置参考：
1. [storm-kafka demo][2]
2. [stackoverflow][3]
3. [gist][4]

[1]: https://stackoverflow.com/questions/34627302/noclassdeffounderror-kafka-api-offsetrequest
[2]: https://github.com/roc-wong/storm-study/blob/master/storm-kafka/src/main/resources/application.yaml
[3]: https://stackoverflow.com/questions/50549650/storm-kafka-set-startoffsettime-to-kafka-api-offsetrequest-latesttime-in-apache/50549945
[4]: https://gist.github.com/srdo/33fb8e2618fb650114504c90bc20d526#file-kafka_test-yaml-L41

