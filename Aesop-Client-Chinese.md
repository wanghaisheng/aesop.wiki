### Aesop Client

Aesop Client registers with the Relay for events. The events received are consumed at the client. The basic usage of client is mentioned in the [Architecture](https://github.com/Flipkart/aesop/wiki/Aesop-Architecture) section of the wiki.

One of the common use cases at the client is to transform the event and store in a data store.
Aesop client provides pluggable modules that could be used to perform these operations.

The following modules play a role 
* [Aesop Client Consumer Chinese](https://github.com/Flipkart/aesop/wiki/Aesop-Client-Consumer)
* [Event Mapper and Transformer Chinese](https://github.com/Flipkart/aesop/wiki/Event-Mapper-and-Transformer)
* [Data Layer Chinese](https://github.com/Flipkart/aesop/wiki/Data-Layer)
