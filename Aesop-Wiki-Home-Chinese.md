Aesop is a keen observer of changes that can also relay change events reliably to interested parties. Provides useful infrastructure for building Eventually Consistent data sources and systems.          

Aesop 主要用于源与多个可能使用不同数据存储的使用者之间变更数据的迁移。同时也支持基于快照的比对。对于数据使用者而言，aesop提供了一个统一的消费变更数据的接口，独立于如何获取变更数据。应用场景如下所示：

is primarily used for reliable data change propagation between a source and number of consumers that optionally use different data stores. It also supports snapshot based change detection. For consumers, it provides a unified interface for change data consumption that is independent of how the data change is sourced. A couple of example uses of Aesop is as follows:

* 电商网站首页上产品页的变化反映到数据仓库中产品品类的更新

Inventory updates on a warehousing system reflecting on product pages of an eCommerce portal. 
* 将线上的业务数据库中变更数据保存到归档数据库中去，同时将非标准化的schema转换为标准化的schema

Applying data changes from an online transactional data store to an archive data store and in the process transforming data from a normalized schema to a denormalized one.

Aesop用到了[LinkedIn Databus](https://github.com/linkedin/databus)中所介绍的log mining的方式来获取数据变更事件。同时也用到了Databus的基础组件，主要用在获取变更事件。 Event Producer, Relay, Event Buffer, Bootstrap, Event Consumer and System Change Number(SCN) 这些概念是很不错，在Aesop中沿用了它们。

 uses the log mining approach of detecting data changes as described by the [LinkedIn Databus](https://github.com/linkedin/databus) project. It also uses the infrastructure components of Databus, mostly for serving change events. The concept of Event Producer, Relay, Event Buffer, Bootstrap, Event Consumer and System Change Number(SCN) are quite appealing and used mostly as-is in Aesop.

Aesop支持以下数据存储的变更事件的监测：
Aesop supports change event detection from the following data stores:
* MySQL
* HBase
* Any data store with a high throughput iterator service API  
