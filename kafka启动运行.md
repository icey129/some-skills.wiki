kafka操作流程：
1. 启动zookeeper server
	bin/zkServer.sh start
	zokeeper上传文件：
	bin/zkCli.sh create /test-node "`cat my-znode-content.xml`"
	bin/zkCli.sh set /miot/centeredconfig/kafka.ini "`cat kafka.ini`"
2. 进入zookeeper client 观察kafka的结点
	bin/zkCli.sh -server 127.0.0.1:2181
3. 启动kafka server (brokers,需要几个broker，开几个server，配置server.propertities)
	bin/kafka-server-start.sh config/server.properties &
4. 创建topic
	bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 2 --partitions 2 --topic test
	查看topic list
	bin/kafka-topics.sh --list --zookeeper localhost:2181
	查看具体的topic：
	bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic multi-replica
	更改topic的partition:
	bin/kafka-topics.sh --alter --topic topic1 --zookeeper zkip:2181/kafka --partitions 6  
	更改topic的replica: (https://www.cnblogs.com/honeybee/p/5671369.html)
	增加Topic的副本的json文件addReplicas.json
	执行topic增加副本操作
 	bin/kafka-reassign-partitions.sh --zookeeper 127.0.0.1:2181 --reassignment-json-file conf-json/addReplicas.json --execute
 	bin/kafka-reassign-partitions.sh --zookeeper 127.0.0.1:2181 --reassignment-json-file conf-json/addReplicas.json --verify

5. 启动kafka producer
	bin/kafka-console-producer.sh --broker-list localhost:9093 --topic multi-replica
	bin/kafka-console-producer.sh --broker-list localhost:9092 localhost:9093 localhost:9094 --topic multi-replica
	
6. 启动kafka consumer
	bin/kafka-console-consumer.sh --zookeeper localhost:2181 --from-beginning --topic multi-replica
	查看consumer group 
	bin/kafka-consumer-groups.sh --bootstrap-server 127.0.0.1:9092 --list --new-consumer
	bin/kafka-consumer-groups.sh --bootstrap-server 127.0.0.1:9092 --new-consumer --group cluster.com.xiaomi.miot.kafka.go.service.testConsumer --describe
	https://www.jianshu.com/p/6233d5341dfe
	https://www.cnblogs.com/AcAc-t/p/kafka_topic_consumer_group_command.html