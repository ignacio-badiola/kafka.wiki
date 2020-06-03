# Kafka Setup 

There are two ways to setup kafka and zookeper in your local environment.

## Install

### Option 1: Using homebrew (RECOMENDED)

- In cmd run: `brew install kafka` 

**IMPORTANT NOTE**
You will have access to all kafka commands out of the box

### Option 2: Using binaries
- Download latest stable version of kafka from [here][apache-kafka]
- In cmd run:
  - mv ~/Downloads/kafka_2.12-2.5.0.tgz .
  - tar xvf kafka_2.12-2.5.0.tgz  

**IMPORTANT NOTE**

You can find all kafka commands (scripts) located under `KAFKA_DIRECTORY/bin/` directory.
Example: `KAFKA_DIRECTORY/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe`

To avoid using installation directory on each cmd you must add the following lines to your `~/.bash_profile`, `~/.zshrc` or the terminal of your preference.
```
# Kafka config
export PATH="$PATH:/Users/mac-64/Documents/Learning/Kafka/kafka_2.12-2.5.0/bin"
```

## Configurations

Step into the folder where kafka was installed/extracted (lets call it **KAFKA_DIRECTORY**)
Example of **KAFKA_DIRECTORY**: `/Users/mac-64/Documents/Learning/Kafka/kafka_2.12-2.5.0`

Now follow next configuration steps:

- Create a new folder where to save kafka data: `mkdir data`
- Create one folder for each server:
  - zookeeper: `mkdir data/zookeeper`
  - kafka: `mkdir data/kafka`
- Change **kafka** server properties: `nano config/server.properties`
  - under **Logs Basics** section change where to save kafka logs: `log.dirs=KAFKA_DIRECTORY/data/kafka`
  - under **Logs Basics** section change default number of partitions on new topic creation: `num.partitions=3
- Change **zookeeper** server properties: `nano config/zookeeper.properties`
  - change the directory where the snapshot is stored: `dataDir=KAFKA_DIRECTORY/data/zookeeper`

## Start servers
- ZOOKEEPER: `zookeeper-server-start.sh config/zookeeper.properties`
- KAFKA: `kafka-server-start.sh config/server.properties`

## Check installation

<!-- References -->
[apache-kafka]: https://kafka.apache.org/downloads
