This is an of how to set up kafka using a simple docker compose file: `zookeeper-kafka.yml`

The docker compose file definition will:
- setup one kafka server:
  - 1 broker, 3 partitions and only one ISR (In-Sync Replica)
  - named `kafka1`
  - port: `9092`
- setup one zookeeper server:
  - named `zoo1` 
  - port: `2181`
- create a topic named `myCustomTopic` where to publish (produce) or pull (consume) messages

### zookeeper-kafka.yml
```
version: '2'

services:
  zoo1:
    image: wurstmeister/zookeeper:latest
    hostname: zoo1
    ports:
      - "2181:2181"
    environment:
        ZOO_MY_ID: 1
        ZOO_PORT: 2181
        ZOO_SERVERS: server.1=zoo1:2888:3888
    volumes:
      - ./zookeeper/zoo1/data:/data
      - ./zookeeper/zoo1/datalog:/datalog

  kafka1:
    image: wurstmeister/kafka:2.12-2.5.0
    hostname: kafka1
    ports:
      - "9092:9092"
    environment:
      KAFKA_LISTENERS: PLAINTEXT://:9092
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://127.0.0.1:9092
      KAFKA_ZOOKEEPER_CONNECT: "zoo1:2181"
      KAFKA_BROKER_ID: 1
      KAFKA_LOG4J_LOGGERS: "kafka.controller=INFO,kafka.producer.async.DefaultEventHandler=INFO,state.change.logger=INFO"
      KAFKA_DELETE_TOPIC_ENABLE: 'true'
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: 'true'
      KAFKA_CREATE_TOPICS: "myCustomTopic:3:1"
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    volumes:
      - ./kafka/kafka1/data:/var/lib/kafka/data
    depends_on:
      - zoo1

```

**Images used:**
- [kafka](https://github.com/wurstmeister/kafka-docker)
- [zookeeper](https://github.com/wurstmeister/zookeeper-docker)


**Check docker containers:** `docker ps`
```
CONTAINER ID        IMAGE                           COMMAND                  CREATED             STATUS              PORTS                                                NAMES
0b276fb6f59d        wurstmeister/kafka:2.12-2.5.0   "start-kafka.sh"         2 minutes ago       Up 2 minutes        0.0.0.0:9092->9092/tcp                               my-kafka-project_kafka1_1
539cc009130d        wurstmeister/zookeeper:latest   "/bin/sh -c '/usr/sb…"   2 minutes ago       Up 2 minutes        22/tcp, 2888/tcp, 3888/tcp, 0.0.0.0:2181->2181/tcp   my-kafka-project_zoo1_1
```


## Start
  ```
  docker-compose -f docker/zookeeper-kafka.yml up
  ```
## Stop
  ```
  docker-compose -f docker/zookeeper-kafka.yml down
  ```
