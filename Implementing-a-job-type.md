Assuming the scheduler and worker controllers are set up, the next step, of course, would be implementing the actual logic of jobs to be executed. 
For this purpose, the package work4j-execution contains a special class "JobExecutorBase". Every job type implementation should be derived from this class.

## Implementing Echo Job
There is, in fact, only one method that should be implemented - "execute()". 
Here is an example:
```java
public class EchoJob extends JobExecutorBase {
    
    /**
     * Creates new instance based on context
     * 
     * @param context The context of executor
     */
    public EchoJob(JobExecutorContext context){
        super(context);
    }
    
    /**
     * The job implementation  
     * 
     * @throws JobExecutorException 
     */
    @Override
    public void execute() throws JobExecutorException {
            
        // get printer module for this job type
        var printer = this.context.<PrinterModule>getModuleOr("PRINTER", null);
        
        // check if printer module is there
        if(printer == null){
            throw new JobExecutorException("A printer module is required for this job");
        }
        
        // the full path to job
        var path = String.format("%s%s", this.context.getFolder(), this.context.getName());

        // get the message from payload
        var message = this.context.getValue("MESSAGE", "EMPTY MESSAGE");

        // print the given message
        printer.print(String.format("The job %s says %s", path, message));
    }
}

```

The example above demonstrates how the job type should be implemented. In a nutshell, it should contain at least:
* A constructor that accepts a reference to executor context (JobExecutorContext),
* An execute() method containing the main logic of the job.

## The Executor Context
Every job one way or another needs some input data, dependent modules to use, and a way to store the output of iteration. This is where the concept of Executor Context arises. The context is a mandatory part of every job and provides methods to support the following:
* Getting identifier of the job executing that has fired,
* Getting identifier of the original job definition,
* Getting Type, Name, Folder of the job,
* Getting any value provided as an input by job payload,
* Getting any module/object registered for the job type as a dependency,
* Storing any output value as a result of job iteration.