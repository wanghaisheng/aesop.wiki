由于aesop主体依赖databus，有必要解释一下各个组件在databus中的作用
    Relay : An implementation of the Databus Relay that uses a Producer to create change events of the sample 'Person' type.
    Relay Client : An implementation of a Consumer that connects to the sample Relay and consumes change events of the sample 'Person' type.
    Bootstrap Producer : A Bootstrap i.e. special Consumer that is used for creating snapshots for change events of the sample 'Person' type. Stores these snapshots in a MySQL DB.
    Bootstrap Server : A Bootstrap server that provides a Http interface for slow Consumers to run catch-up queries on. Returns snapshots stored by the 'Bootstrap Producer' for change events of the sample 'Person' type.
    Bootstrap Client : A sample bootstrap consumer that consumes snapshots in catch-up mode for change events of the sample 'Person' type.


