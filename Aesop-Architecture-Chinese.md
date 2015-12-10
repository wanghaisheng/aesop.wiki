This page describes the overall Aesop architecture. It details architecture principles, system design and technologies used in building Aesop. The [[Change Propagation Approach]] is a recommended read for an introduction to the architecture. Key APIs for extensibility are also discussed here.

## Design Principles
Aesop has some capabilities of a streaming ETL(Extract Transform Load) system. It provides flexibility in defining each part of the ETL process. As a Change Propagation system it extends the ETL capability to also listen to data changes in the source database - the extent of this capability varies by database type.
Design principles in Aesop:
* Reliable Change detection mechanism. Should survive process failures and ability to recover and resume.
* Enable eventual consistency by guaranteeing atleast-once delivery of change events.
* Unified interface for change event consumers, irrespective of how and from where the events are sourced.
* Horizontally scalable event sourcing and consumption
* High-availability for various components in the change propagation pipeline
* Metrics and monitoring 

## Key components of the Aesop architecture
The key components in the Aesop architecture are:

| Component | Capability Description | Implementation notes |
|:----------|:-----------------------|:---------------------|
|  Runtime container |  Provides ability to deploy and manage life-cycle of deployed components | Trooper runtime that manages Spring Application contexts providing DI(Dependency Injection)   
|  Module management | Ability to deploy and manage multiple components fairly independently | A Runtime registry of LinkedIn Databus ServerContainer instances that are created from Spring configuration files. Also provides class-loader isolation and ability to independently start and shutdown ServerContainer instances.
| Relay | Hosts Event producers and enables consumers to register and consume events | LinkedIn Databus Relay. Enhanced in Aesop for configurability, metrics collection and admin console
| Event Producer | Sources events from source data store | LinkedIn Databus implementation ported and enhanced in Aesop. Supports Push and Pull mechanisms. Pull is based on data snapshots created using Trooper batch and Netflix Zeno
| Client & Event Consumers | Listens to change events by connecting to a Relay or Bootstrap server | LinkedIn Databus consumer implementations. Enhanced in Aesop for bootstrapping, configurability and admin console
| Bootstrap producer | Relay client that consumes events and stores it in a snapshots database | LinkedIn Databus Bootstrap producer that stores data in MySQL database. Enhanced in Aesop for configurability.
| Bootstrap server | Server for bootstrapping new event consumers and those that fall off a Relay | LinkedIn Databus Bootstrap server. Enhanced in Aesop for configurability.
 

## Logical Architecture

![Overall Architecture](https://github.com/Flipkart/aesop/raw/master/docs/Overall_architecture.png)

The typical change propagation flow in the pipeline is as follows:

* An Aesop Relay is started with one or more configured Event producers. A sample configuration of a relay with Event producer is here : [Sample Relay Configuration](https://github.com/Flipkart/aesop/blob/master/samples/sample-hbase-relay/src/main/resources/external/spring-relay-config.xml). The name of the configuration file is fixed as `spring-relay-config.xml`. You may have multiple such files in the deployment directory. The Trooper runtime picks these files and loads Relay and Event Producer instances defined in these files. Each such configuration file is managed as a separate deployment module by Trooper.
    * Each Relay's configuration is defined by an instance of `RelayConfig`. It contains information about such details as listening port, Event buffer allocation policy, Location for storing checkpoints etc. 
    * An Event Producer is associated with a Relay using source configuration i.e. `PhysicalSourceConfig` containing one or more `LogicalSourceConfig`definitions. The Relay configuration file contains these definitions.
    * The Relay instance is created by a Factory i.e. `DefaultRelayFactory`. This factory takes a relay configuration and one or more instances of `ProducerRegistration` that associates an Event producer with a source configuration.
* Each Event producer is started by the Relay after initialization using the last seen SCN (System Change Number). The Event producer implementation executes cycles of event sourcing/production and at the end of each cycle, checkpoints the last seen SCN.  
* The event format varies by source type and usually requires a mapper for transforming it from the source format (bin log or WAL) to the Avro defined type. The Avro type and schema is picked up from the Relay's schema registry based on the type name specified in `LogicalSourceConfig`. The mapped Avro objects are appended to the Event buffer created by the Relay that started the Event producer. The change events are now ready for consumption.
* A Aesop Client is started with one or more configured Event consumers. A sample configuration of a Client with Event consumer is here : [Sample Client Configuration](https://github.com/Flipkart/aesop/blob/master/samples/sample-client/src/main/resources/external/spring-client-config.xml). The name of the configuration file is fixed as `spring-client-config.xml`. You may have multiple such files in the deployment directory. The Trooper runtime picks these files and loads Client and Event Consumer instances defined in these files. Each such configuration file is managed as a separate deployment module by Trooper.
    * Each Client's configuration is defined by an instance of `ClientConfig`. It contains information about such details as listening port, properties for data puller, Location for storing checkpoints etc. 
    * An Event Consumer is associated with a Client using `RelayClientConfig` that points to a running relay and the Avro change event type that the consumer is interested in . The Client configuration file contains these definitions.
    * The Client instance is created by a Factory i.e. `DefaultClientFactory`. This factory takes a client configuration and one or more instances of `ConsumerRegistration` that associates an Event consumer with a source configuration.
    * The Client configuration may optionally also have a `BootstrapClientConfig`. This configuration refers to a Bootstrap server that may be used by the client for cold starts or when it falls off the relay. The client consumes snapshots from the Bootstrap server to catchup with the Relay and then switches to online consumption mode.
* Each Event consumer is started by the Client after initialization using the last seen SCN (System Change Number). The Event consumer listens to a callback event for each change event consumed off the Relay or Bootstrap server. The event payload is of the Avro change event type. 
* Each consumer may process the change event differently. Real consumers in a change propagation pipeline might write it to a downstream data store, log file or secondary index to enable searching.
* The Bootstrap producer is a special kind of Event consumer that writes the change events to the MySQL snapshots database. This database is used by the Bootstrap server to serve data to consumers as described above.
* The Aesop and Databus statistics collectors collect metrics and expose them via JMX. The dashboard uses these metrics to provide a real-time view of the change propagation pipeline. Some users of Aesop also consume the JMX metrics directly and push these to time series databases such as StatsD/Graphite and enable alerting using tools like Skyline. The JMX Monitor component is soon to be open sourced. Alternatives for this include [jmxtrans](https://github.com/jmxtrans/jmxtrans)

The component separation and design abstraction has these benefits:

* Ability to reuse existing Producers, Relays and Client interfaces and implementations to create a change propagation pipeline where only event mapping and transformations need to be implemented.
* Configuration driven deployment of multiple producers, relays or consumers on a server container instance. Life-cycle isolation across multiple components deployed on the same runtime.
* Interface abstraction for most components. Enables creation and use of database specific change event producers (e.g. Postgres) and Consumers (e.g. indexing MySQL data on Lucene/Solr/Elastic Search)
* Start with Pull (snapshot based) change propagation and move to Push (replication based) implementation when data freshness matters. Move back and forth beteen the two implementations while preserving the consumer interface.
* Live monitoring using the Relay dashboard and detailed metrics via JMX

## Aesop modules
The [[Maven dependencies]] page lists the various modules of Aesop along-with a brief description of the contained implementation. You may re-visit the page to understand how the design layers and component grouping described in this page map to implementation modules.

## Extensibility
Aesop and the technology stack it leverages has reasonable API and configurability which enable developers to create new Event producer and consumer implementations. The extension mechanisms include:
* Event Data mappers - These are interface implementations used with one of the supported Event producers in Aesop. For e.g. [BinLogEventMapper](https://github.com/Flipkart/aesop/blob/master/producers/mysql-producer/src/main/java/com/flipkart/aesop/runtime/producer/mapper/BinLogEventMapper.java) for MySQL, [SepEventMapper](https://github.com/Flipkart/aesop/blob/master/producers/hbase-producer/src/main/java/com/flipkart/aesop/runtime/producer/hbase/SepEventMapper.java) for HBase and [DiffChangeEventMapper](https://github.com/Flipkart/aesop/blob/master/producers/diff-producer/src/main/java/com/flipkart/aesop/serializer/stateengine/DiffChangeEventMapper.java) for Zeno.
* Event Producers - These are implementations of the Aesop [AbstractEventProducer](https://github.com/Flipkart/aesop/blob/master/runtimes/runtime-relay/src/main/java/com/flipkart/aesop/runtime/producer/AbstractEventProducer.java) or [AbstractCallbackEventProducer](https://github.com/Flipkart/aesop/blob/master/runtimes/runtime-relay/src/main/java/com/flipkart/aesop/runtime/producer/AbstractCallbackEventProducer.java) abstract classes or the LinkedIn Databus `EventProducer` interface. 
* Event Consumers - These are implementations of the LinkedIn Databus `AbstractDatabusCombinedConsumer` abstract class.
* Declarative, Dependency-Injection driven deployments of change propagation pipeline - Convention-over-configuration approach of defining Relay, Event producers and Consumers as beans in files by name : `spring-relay-config.xml` , `spring-client-config.xml` `spring-bootstrap-producer-config.xml` and `spring-bootstrap-config.xml` See sample modules for examples of each type.