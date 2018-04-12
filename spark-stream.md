- change java version [ref](https://stackoverflow.com/questions/21964709/)

- run spark stream and kafka:

First you need start kafka zookeeper, server, and a producer. See this [link](https://kafka.apache.org/quickstart).
``` # in the spark-2.3.0
bin/spark-submit --packages org.apache.spark:spark-sql-kafka-0-10_2.11:2.3.0 examples/src/main/python/sql/streaming/structured_kafka_wordcount.py localhost:9092 subscribe test
# here the port 9092 is the same as the producer's
# here the topic is 'test'
```
