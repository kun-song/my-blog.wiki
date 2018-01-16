## 安装

下载解压，然后修改 `config/server.properties` 配置文件：

```
// 将 x.x.x.x 替换为 broker 的 IP 地址
advertised.listeners=PLAINTEXT://x.x.x.x:9092
// 将 y.y.y.y 替换为真实 Zookeeper 地址
zookeeper.connect=y.y.y.y:2181
```

如果不修改 `advertised.listeners` 会报如下错误：

```
org.apache.kafka.common.network.InvalidReceiveException: Invalid receive (size = 1903259917 larger than 104857600)
```

## 启动

Kafka 依赖 Zookeeper，首先需要启动 Zookeeper，启动后在 broker 中使用如下命令测试 Zookeeper 是否可用：

```
telnet y.y.y.y 2181
srvr  // 打印 Zookeeper 版本
```

接下来启动 Kafka：

```
./kafka-server-start.sh ../config/server.properties
```

此时在 centos 7.2 中会报如下错误：

```
sed: invalid option -- 'E'
Usage: sed [OPTION]... {script-only-if-no-other-script} [input-file]...
```

原因是 `sed` 命令在 centos 系统中无 `-E` 参数，需要修改 `config/kafka-run-class.sh` 文件，将 `sed -E` 修改为 `sed -e`：

```
JAVA_MAJOR_VERSION=$($JAVA -version 2>&1 | sed -e -n 's/.* version "([^.-]*).*"/\1/p')
```

修改后即可正常启动。

## 命令行工具

`bin` 目录下提供了丰富的命令行工具集，可以实现创建主题、产生消息、消费消息等任务。

首先创建一个名为 `test` 的主题：

```
./bin/kafka-topics.sh --create --zookeeper y.y.y.y:2181 --replication-factor 1 --partitions 1 --topic test
```

查看当前系统中的主题列表：

```
./kafka-topics.sh --list --zookeeper y.y.y.y:2181
```

产生消息，并写入 `test` 主题：

```
./kafka-console-producer.sh --broker-list x.x.x.x:9092 --topic test
```

消费 `test` 主题中的消息：

```
./kafka-console-consumer.sh --zookeeper x.x.x.x:2181 --topic test --from-beginning
```

## 生产者

同步方式：

```scala
object KafkaSync {

  def start(): RecordMetadata = {
    val p: Properties = new Properties()
    p.put("bootstrap.servers", "100.114.161.210:9092")
    p.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer")
    p.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer")

    val producer = new KafkaProducer[String, String](p)
    val record = new ProducerRecord[String, String]("test", "Hello", "world")

    val metaData = producer.send(record).get()
    producer.flush()
    producer.close()

    metaData
  }

}
```

异步方式（Java 风格）：

```scala
object KafkaAsync {

  def start(): Unit = {
    val p: Properties = new Properties()
    p.put("bootstrap.servers", "100.114.161.210:9092")
    p.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer")
    p.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer")

    val producer = new KafkaProducer[String, String](p)
    val record = new ProducerRecord[String, String]("test", "Hello", "world")

    producer.send(record, ProducerCallback)

    producer.flush()
    producer.close()

  }

  object ProducerCallback extends Callback {
    override def onCompletion(metadata: RecordMetadata, exception: Exception): Unit =
      if (exception != null) exception.printStackTrace()
      else println("async " + metadata)
  }

}
```

异步方式（Scala 风格）：

```scala
object KafkaAsync2 {

  def start(): Unit = {
    val p: Properties = new Properties()
    p.put("bootstrap.servers", "100.114.161.210:9092")
    p.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer")
    p.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer")

    val producer = new KafkaProducer[String, String](p)
    val record = new ProducerRecord[String, String]("test", "Hello", "world")

    producer.send(record, (meta: RecordMetadata, exception: Exception) => {
      if (exception != null) exception.printStackTrace()
      else println("async " + meta)
    })

    producer.flush()
    producer.close()

  }

  implicit def f2ck(f: (RecordMetadata, Exception) => Unit): Callback =
    new Callback {
      override def onCompletion(metadata: RecordMetadata, exception: Exception): Unit = f(metadata, exception)
    }

}
```

## 消费者



