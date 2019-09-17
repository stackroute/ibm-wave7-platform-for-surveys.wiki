# About

Kafka is a distributed streaming platform that is used publish and subscribe to streams of records. Kafka is used for fault tolerant storage. Kafka replicates topic log partitions to multiple servers. Kafka is designed to allow your apps to process records as they occur. Kafka is fast and uses IO efficiently by batching and compressing records. Kafka is used for decoupling data streams. Kafka is used to stream data into data lakes, applications, and real-time stream analytics systems.

![Kafka ](http://cloudurable.com/images/Kafka-Decoupling-Data-Streams.svg)

# Download and Install 

1. To download Apache Kafka in Ubuntu,

   [Download the latest stable version of Kafka from HTTP mirror ]
   (https://www.apache.org/dyn/closer.cgi?path=/kafka/2.3.0/kafka_2.12-2.3.0.tgz)

1. Unzip this file. The Kafka instance (Broker) configurations are kept in the config directory.

1. Go to the config directory. Open the file server.properties.

1. Remove the comment from listeners property, i.e. listeners=PLAINTEXT://:9092. The Kafka broker will listen on port 9092.

# Commands to run and stop Kafka
 
### Go to the Kafka home directory and execute the command
 bin/zookeeper-server-start.sh config/zookeeper.properties
 ./bin/kafka-server-start.sh config/server.properties.

### Stop the Kafka broker through the command 
bin/zookeeper-server-stop.sh config/zookeeper.properties
./bin/kafka-server-stop.sh.

# Commands

### Send some messages :

Kafka comes with a command line client that will take input from a file or from standard input and send it out as messages to the Kafka cluster. By default, each line will be sent as a separate message.

Run the producer and then type a few messages into the console to send to the server.
1. > bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
1. This is a message
1. This is another message

### Start a consumer :

Kafka also has a command line consumer that will dump out messages to standard output.
1. > bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
1. This is a message
1. This is another message

# Kafka Use Cases

Kafka is used for stream processing, website activity tracking, metrics collection and monitoring, log aggregation, real-time analytics, CEP, ingesting data into Spark, ingesting data into Hadoop, CQRS, replay messages, error recovery, and guaranteed distributed commit log for in-memory computing (microservices).

