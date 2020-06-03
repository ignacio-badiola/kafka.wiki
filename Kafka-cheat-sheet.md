Welcome to the kafka cheat sheet where you can find useful commands!

**How to describe all topics:** `kafka-topics --bootstrap-server localhost:9092 --describe`
```
Topic: myCustomTopic      PartitionCount: 3       ReplicationFactor: 1    Configs: segment.bytes=1073741824
Topic: myCustomTopic      Partition: 0    Leader: 1       Replicas: 1     Isr: 1
Topic: myCustomTopic      Partition: 1    Leader: 1       Replicas: 1     Isr: 1
Topic: myCustomTopic      Partition: 2    Leader: 1       Replicas: 1     Isr: 1
```

