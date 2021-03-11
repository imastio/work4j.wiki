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

## Connecting to the cluster
In order to connect a worker to a certain cluster, a module called "Worker Connector" should be used. But in order to use it, you will need to have a working Scheduler Channel. 
Scheduler Channel is an interface to interact with Scheduler Controller. In case if everything is deployed together, you can simply use BundledSchedulerChannel, otherwise, you will need to implement a custom channel. For example, if the scheduler is exposed as a REST API, you will need to implement Scheduler Channel as an HTTP Client for that API. 

This is how you can connect a worker to the cluster.
```java
// connect and get the worker
var clusterWorker = new WorkerConnector(config, channel).connect();
```
As mentioned in the configuration, there three models of clustering. 
### Balanced
In case if you need to share the load between workers in the cluster, you will use balanced clustering. Every worker that joined the cluster as a balanced worker will share the load with other balanced workers.

### Replica
Sometimes, you may need to replicate the work that is assigned to the cluster. In this case, every worker that joined the cluster as a replica worker will all the work assigned to the cluster regardless of any other balanced or replica workers.

### Exclusive
In case if the worker wants to be the only active worker in the cluster, it should connect as an exclusive worker. If there is already a worker in the cluster that is not idle, connecting will fail.

## Creating and Starting the Worker Controller
At last, once the worker has successfully connected to the cluster, the Worker Controller can be created to start executing jobs.
Here is how to do that:
```java
var workerController = WorkerControllerBuilder
        .builder(config)
        .withChannel(channel)
        .withWorker(clusterWorker)
        .withJobExecutor("ECHO_JOB", context -> new EchoJob(context))
        .withModule("ECHO_JOB", "PRINTER", new PrinterModule())
        .build();
```

In this example, as you can see, we create a Worker Controller that supports the execution of any job having type ECHO_JOB. Using the builder method "withJobExecutor" you can register any number of executors that are implemented to run your jobs of a certain type. Also, in case if the job executor depends on one or more modules, you can register its dependencies using "withModule" builder method.

That is it! Now you can start the worker as follows:
```java
workerController.start();
```