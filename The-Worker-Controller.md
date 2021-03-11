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
| Cluster | The name of target cluster to join | / |
| Clustering Type| The type of cluster. Allowed values: EXCLUSIVE, BALANCED, and REPLICA | N/A |
| Name | The name of the worker (should be unique within the cluster) | Default value depends on clustering type. |
| Persistence Type | Defines how workers will store their data, and if possible, organize balancing. Allowed methods are based on Quartz: NO, MYSQL, MSSQL, ORACLE, POSTGRES, WEBLOGIC | NO |
| Data Source URI | The URI to the JDBC or other data source for persistence | N/A |
| Data Source | The name of the data source. Can have any value. | N/A |
| Data Source Username | The username of data source (database username)  | N/A | 
| Data Source Password | The password of data source (database password)  | N/A |
| Polling Rate | The frequency of synchronization between worker and scheduler by polling | 0 |
| Parallelism | Indicates how many threads the worker is allowed to use for scheduling jobs | N/A |
| Worker Registration Tries | Indicates how many times the worker should try to connect to the cluster | N/A |
| Heartbeat Rate | The frequency of heartbeat signals from worker to scheduler | N/A |
