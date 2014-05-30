## Description
This page gives information about workflow parallelisation.

## Architecture
Parallelisation is managed principally by the ```OrganiserAgent```. It uses the ```RuleEngine``` to decide when a ```RequestJob``` becomes runnable. It also continuously inform ```TaskManager``` about the state of ```JobRequests``` (WAITING, RUNNING, DONE, ...).

The following diagram shows a user launching an ```Handler``` and another one launching a ```JobRequest```.
![Alt attribute text Here](attachments/workflowArchitecture.jpg|thumbnail)

## Configuration
There are two ways to configure the [[#rules]], sorted by decreasing priority, without any configuration a default rules file will be used that allows all jobs to run.

1. by adding the rules file ```workflow.drl``` into the ```META-INF``` resources directory in server module
1. by calling, in the server plugin initialisation:
```java
workflowServerPlugin.getConfiguration().addRulesFile(File yourCustomRulesFile);
or
workflowServerPlugin.getConfiguration().addRulesFile(URL yourCustomRulesFileUrl);
```

## Adding new attributes to the jobs used in the rules
It is possible to do this by extending ```AbstractJobBuilder```.
<u>Example</u>
```java
import com.agf.XXX.ImportJob;
...

WorkflowServerPlugin workflow = ...;

workflow.getConfiguration().registerJobBuilder(new AbstractJobBuilder()) {

    @Override
    public boolean accept(JobRequest jobRequest) {
        return "import".equals(jobRequest.getType());
    }


    @Override
    public Job createJob(JobRequest jobRequest, Job job, UserId userId) {
        try {
            return createJobImpl(jobRequest, job, userId);
        }
        catch (SQLException e) {
            throw new RuntimeException(
                  "Impossible to create the object Job related to JobRequest "
                  + jobRequest.getId(), e);
        }
    }

    private Job createJobImpl(JobRequest jobRequest, Job job, UserId userId) throws SQLException {
        // two ways to implement it
        
        // 1° using a map of attibutes (less friendly to manipulate in rules)
        job.getArgs().put("somewhere", "someone");
        return job;

        ...

        // 2° creating a new ```Job```
        ImportJob importJob = new ImportJob(job);
        importJob.setSomewhere("someone");
        return importJob
    }
}
```

{anchor:rules}
## How to write rules?
Rules are bases on [[Drools|swdev:Drools]] API.
Actually, the default language used to write a rule is Java.

<u>Example:</u> this is the code of the default rules file, it allows only one job at a time
```java
package com.agf.workflow.server.organiser;
import com.agf.workflow.common.organiser.JobMock;
import com.agf.workflow.common.organiser.Job;
import com.agf.workflow.common.organiser.Job.State;

rule "Only one RUNNING"
when
    job1: Job( state == State.NEW )
    job2: Job( state == State.RUNNING )
then
    job1.setState(State.WAITING);
    update(job1);
end

rule "Change NEW to RUNNING"
when
    job: Job( state == State.NEW )
then
    job.setState(State.RUNNING);
    update(job);
end
```
<u>Example:</u> this rule doesn't allow broadcast jobs to run when import job is running
```
package com.agf.workflow.server.organiser;
import com.agf.workflow.common.organiser.JobMock;
import com.agf.workflow.common.organiser.Job;
import com.agf.workflow.common.organiser.Job.State;

 rule "import locking export"
 when
    job1: Job( state == State.NEW && type == "broadcast")
    job2: Job( state == State.RUNNING && type == "import")
 then
    job1.setState(State.WAITING);
    update(job1);
 end

 rule "Other jobs can run"
 when
     job: Job( state == State.NEW )
 then
     job.setState(State.RUNNING);
     update(job);
 end
```