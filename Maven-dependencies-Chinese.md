This page lists Maven Dependencies for applications that intend to use Aesop libraries.
本页介绍了欲使用Aesop库时应用到的Maven依赖

## Aesop release repository
Aesop builds are distributed via the [Clojars](https://clojars.org/) community maintained repository for open source libraries. 

Aesop是通过 [Clojars](https://clojars.org/)社区所维护的开源库的仓库来对外发布的。

Add the following repository to your Maven settings or project POM build file to access releases builds:

在你的工程pom文件中或Maven配置文件中添加如下repository来访问发布的版本：

```xml
<repository>
    <id>clojars</id>
    <name>Clojars repository</name>
    <url>https://clojars.org/repo</url>
</repository>
```

## Maven artifacts

Aesop is made up of multiple modules. These modules allow users to compose/create Relays using existing event producers and consumers (or) create own Relay implementations for data stores that are yet not readily available in Aesop.
Version of these artifacts map to stable releases. For e.g. **1.0.0** for Version 1.0.0.

Aesop包含了多个模块。用户通过这些模块可以使用现有的event producer和consumer来形成Relay或者自行实现那些Aesop中还没有的针对不同数据存储的Relay。


### Event Producers
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.aesop     | mysql-producer   |    Aesop Event producer 中针对 MySQL 的实现 
| com.flipkart.aesop     | mysql-hbase   |    Aesop Event producer 针对 HBase 的实现
| com.flipkart.aesop     | diff-producer   |    Aesop Event producer implementation from Netflix Zeno snapshots and deltas 

### Runtime
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.aesop     | runtime   |    启动JVM，启动一到多个已配置好的Databus ServerContainer实例(Netty NIO socket listener) 来接收请求。同时也管理已部署的服务端container的生命周期。其中包含了基于Jetty的管理界面。Launches the JVM and starts up one or more configured Databus ServerContainer instances (Netty NIO socket listener) for accepting requests. Also manages lifecycle of deployed server containers. Has embedded Jetty based admin console.

### Runtime instances
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.aesop     | runtime-relay   |    Relay runtime. Also has base implementations of Event producers.
| com.flipkart.aesop     | runtime-client   |    Client runtime. Also has base implementations for registering Event consumers on Relays.
| com.flipkart.aesop     | runtime-client-cluster   |    Clustered Client runtime. Supports HA and Load-balancing using Zookeeper via Apache Helix.
| com.flipkart.aesop     | runtime-client-bootstrap-producer   |    Bootstrap data producing Client runtime. Optional module and has concrete implementation that writes snapshots to MySQL database.
| com.flipkart.aesop     | runtime-bootstrap   |    Bootstrap server runtime for new clients or those that fall off the Relay and need to catchup. Optional module and has concrete implementation that reads snapshots from MySQL database.
| com.flipkart.aesop     | runtime-snapshot-serializer   |    Trooper Batch Job Step and Writer implementations for initializing and writing Netflix Zeno state engine instances for storing snapshots and deltas.

### Samples
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.aesop     | sample-memory-relay   |    Simple Memory based Event producer and Relay
| com.flipkart.aesop     | sample-client   |    Simple Consumer that logs consumed events to console/log file
| com.flipkart.aesop     | sample-client-bootstrap-producer   |  Bootstrap producer that consumes events off a configured Relay and writes it to the configured MySQL bootstrap snapshots database
| com.flipkart.aesop     | sample-bootstrap-server   |    Bootstrap server that serves snapshot and catchup requests of clients from the configured MySQL bootstrap snapshots database              
| com.flipkart.aesop     | sample-mysql-relay   |    Relay with MySQL Event producer that maps bin log events to sample Person object
| com.flipkart.aesop     | sample-hbase-relay   |    Relay with HBase Event producer that maps WAL edit events to sample Person object
| com.flipkart.aesop     | sample-client-mysql-relay   |    Simple Consumer for MySQL events that logs consumed events to console/log file
| com.flipkart.aesop     | sample-snapshot-serializer   |    Trooper batch job with Reader for iterating over sample User data using UserService and Serializer implementations for storing the data as Netflix Zeno snapshot and delta files.
| com.flipkart.aesop     | sample-diff-relay   |    Relay with Diff Event producer that maps Netflix Zeno TypeDiff instances to the sample Person change event.

### Utilities
| GroupID/Org | ArtifactID/Name | Description |
|:------------|:----------------|:------------|
| com.flipkart.aesop     | avro-schema-generator   |   Utility module for generating Avro schemas for Datastore Meta data. Currently supports only MySQL