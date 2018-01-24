基本依赖：

```scala
<dependency>
  <groupId>com.typesafe.slick</groupId>
  <artifactId>slick_2.12</artifactId>
  <version>${slick.version}</version>
</dependency>

<dependency>
  <groupId>mysql</groupId>
  <artifactId>mysql-connector-java</artifactId>
  <version>5.1.23</version>
</dependency>

<!-- Slick 默认连接池 -->
<dependency>
  <groupId>com.zaxxer</groupId>
  <artifactId>HikariCP</artifactId>
  <version>2.7.2</version>
  <scope>compile</scope>
</dependency>

<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-nop</artifactId>
  <version>1.7.12</version>
  <scope>test</scope>
</dependency>
```

Slick 默认读取 `resources/application.conf` 中的配置：

```scala
mysql = {
  url = "jdbc:mysql://someIp:3306/someDb?useUnicode=true&characterEncoding=utf-8"
  driver = "com.mysql.jdbc.Driver"
  connectionPool = disabled
  keepAliveConnection = true
  databaseName = "someDb"
  user = "user"
  password = "password"
}
```

定义 `case class`：

```scala
case class Stuff(id: Int, name: String, age: Int)
```