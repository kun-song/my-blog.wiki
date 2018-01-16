安装后，需要修改 `config/server.properties` 配置文件，将 `advertised.listeners` 注释去掉，IP 替换为 broker 的 IP：

```scala
advertised.listeners=PLAINTEXT://x.x.x.x:9092
```

否则会报如下错误：

```scala
org.apache.kafka.common.network.InvalidReceiveException: Invalid receive (size = 1903259917 larger than 104857600)
```

最简单的生产者例子：

```scala
val p: Properties = new Properties()

p.put("bootstrap.servers", "100.114.161.210:9092")
p.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer")
p.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer")

val producer = new KafkaProducer[String, String](p)

val record = new ProducerRecord[String, String]("test", "Hello", "world")

val metaData = producer.send(record).get()

println(metaData)

producer.flush()
producer.close()
```
