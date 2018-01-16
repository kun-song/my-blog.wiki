安装后，需要修改 `config/server.properties` 配置文件，将 `advertised.listeners` 注释去掉，IP 替换为 broker 的 IP：

```scala
advertised.listeners=PLAINTEXT://x.x.x.x:9092
```