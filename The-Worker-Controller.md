The Worker Controller is a central module responsible to make sure every job assigned to the cluster runs according to its schedule.

There are three steps required to set up a worker application:
* Define Worker Configuration,
* Connect to the target Cluster,
* Create and Start the Worker Controller.

## Defining Worker Configuration
The configuration object can be created as follows:
```java
var config = WorkerConfiguration.builder()
        .cluster("/cluster/subcluster/")
        .name("BALANCED_WORKER")
        .clusteringType(ClusteringType.BALANCED)
        .persistenceType(PersistenceType.MYSQL)
        .dataSourceUri("jdbc:mysql://localhost:8810/quartz_scheduler")
        .dataSource("ds")
        .dataSourceUsername("username")
        .dataSourcePassword("password")
        .pollingRate(Duration.ofSeconds(30).toMillis())
        .parallelism(8L)
        .workerRegistrationTries(10)
        .heartbeatRate(Duration.ofSeconds(15).toMillis())
        .build();
```
This controls the main aspects of worker's behavior:

| Property | Description | Default Value |
| --- | --- | --- |
| Cluster | The name of target cluster to join | The cluster "/" is used by default. |
| Cluster | The name of target cluster to join | The cluster "/" is used by default. |
| Cluster | The name of target cluster to join | The cluster "/" is used by default. |
| Cluster | The name of target cluster to join | The cluster "/" is used by default. |



