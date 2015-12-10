### Aesop Client Consumer
Aesop allows consumers to be plugged in. Consumers have been provided that support certain use cases. [AbstractEventConsumer](https://github.com/Flipkart/aesop/blob/master/consumers/client-event-consumer/src/main/java/com/flipkart/aesop/eventconsumer/AbstractEventConsumer.java) needs to be extended to implement a consumer. 

The [default consumer implementation](https://github.com/Flipkart/aesop/blob/master/consumers/client-event-consumer/src/main/java/com/flipkart/aesop/eventconsumer/implementation/DefaultEventConsumerImpl.java) allows the source event to be transformed to a destination event. This allows transformations required across source and destination schemas. The default transformation implementation in Aesop provide config driven transformation across schemas.

The default consumer implementation also allows a data layer to be plugged in. The transformed entity object is sent to the data layer which in turn updates the destination data store.