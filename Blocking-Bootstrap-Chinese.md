### Blocking Bootstrap
![](https://github.com/Flipkart/aesop/blob/master/docs/Blocking%20Startup%20Bootstrap%20%20-%20New%20Page.png)

When the system is being set up for the first time there will be a lot of data that has been accumulated since day one. This data needs to be transformed and stored in destination data store the way it would be done for events in real time. 

However there is an issue in reusing the usual relay and client. Since the throughput of the client would be dependant on that of the destination data store, the clients would fall off the Relay. The buffer in the Relay does not help as the Relay throughput  is far higher than that of Client and hence the buffer fills up and starts overwriting even before the client has been able to pull that event. 

Here the [Blocking Bootstrap](https://github.com/Flipkart/aesop/tree/master/runtimes/runtime-blocking-bootstrap) is useful. It consists of two parts     
* [Blocking Producer](https://github.com/Flipkart/aesop/tree/master/blocking-bootstrap-producers)  : A producer similar to producer in Relay that can pull events from the Source or the events are pushed to it from the Source. Processing related to serialization is skipped.     
* [Partitioned Consumers](https://github.com/Flipkart/aesop/tree/master/runtimes/runtime-blocking-bootstrap/src/main/java/com/flipkart/aesop/runtime/bootstrap/consumer) : Consumers consume only the particular partition in order. Partitioned consumers use Event Mapper and Transformer as well as Data Layer similar to Aesop Clients.

Currently blocking bootstrap producer is implemented for MySql as source.

See [sample](https://github.com/Flipkart/aesop/tree/master/samples/sample-mysql-mysql-blocking-bootstrap) for usage of Blocking Bootstrap 