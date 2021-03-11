The Scheduler Controller is a special service implemented as an entry point for all the scheduler operations. This includes defining jobs, executing them, and any other manipulations. The Scheduler Controller is based on the underlying SchedulerDataRepository which services as a data access interface. 

## The Scheduler Data Repository
This is a special interface that anyone can implement in order to support one or another database. Work4j comes with Scheduler Mongo Repository which is an implementation of the repository interface to support MongoDB as storage. In case if you want to have, let's say, MySQL or MSSQL as storage, you will need to implement Scheduler Data Repository accordingly. 

## Usage Example
In this example, we define a bean to represent the Scheduler Data Repository in Spring.
```java 
    /**
     * The scheduler data repository
     * 
     * @return Returns data repository
     */
    @Bean
    public SchedulerMongoRepisotory schedulerDataRepository(){
        
        // create new repository
        var repo = new SchedulerMongoRepisotory(this.mongoClient(), this.mongoDatabase(), false);
        
        // make sure schema is ready
        repo.ensureSchema();
        
        return repo;
    }
```
As you can see, creating Scheduler Mongo Repository requires three arguments: a reference to a Mongo Client, an instance of Mongo Database, and a flag to switch transactions on/off. 
After creating the repository we call "ensureSchema()" to make sure indexes and other schema attributes are populated properly. 

Once we have a repository, let's create another bean for the Scheduler Controller:
```java
    /**
     * The scheduler controller bean
     * 
     * @return Returns scheduler controller bean
     */
    @Bean
    public SchedulerController schedulerController(){
        return SchedulerControllerBuilder
                .builder()
                .withDataRepository(this.schedulerDataRepository())
                .build();
    }
```

Next, you can simply auto-wire the instance of Scheduler Controller and expose it, say, as a REST or gRPC API. 