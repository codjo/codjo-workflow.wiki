### Introduction
The ```RuleEngine``` is based on ```drools API```.
It is responsible of deciding when a ```Job``` becomes runnable and when it has to wait.
For this purpose, framework and applications provide ```.drl``` files containing rules used by  the ```RuleEngine```. In addition to these rules, ```Job``` instances are inserted into or removed from the ```RuleEngine```, according to the ```workflow system```.


{anchor:Definitions}
### Definitions
#### Rule
A rule has the following syntax:
```
rule "<name>"
    <attribute>*
when
    <conditional element>*
then
    <action>*
end
```
They are coded in ```.drl``` files. When a rule is checked (by ```RuleEngine```), if conditional elements are true, actions are triggered.

#### Fact
Facts populate the working memory. Conditional elements of rules are based on facts.
```Jobs``` are facts. There can be more specialized ```Jobs``` like ```HandlerJobs```.

#### Working memory
The working memory contains facts. When new jobs arrive/finish, they are inserted into/removed from the working memory.


{anchor:How does it work}
### How does it work ?
When some changes append to the ```RuleEngine``` (facts are inserted or removed), rules are checked.
Also when there are new jobs or finished jobs, rules are played and then new jobs can start running.


{anchor:Valid Job state transitions}
### Valid Job state transitions
Writing rules, you will decide to change the state of a Job using job.setState(State). But you must take care of making valid job state transitions.
Valid transitions are as following:
![Alt attribute text Here](attachments/transition.png|thumbnail)


{anchor:Examples}
### Examples
#### Example 1
In this example, first rule makes only one handler per user running at a time.
Second rule makes only one job (not an handler) running at a time.
Third rule makes new jobs become running.

```java|title=defaultRules.drl
package com.agf.workflow.server.organiser;
import com.agf.workflow.common.organiser.Job;
import com.agf.workflow.common.organiser.Job.State;
import com.agf.workflow.server.handler.HandlerJob;
import org.apache.log4j.Logger;


function void debug(String text) {
    Logger.getLogger(RuleEngine.class).debug(text);
}


rule "One handler of the same user is already running"
when
    job: HandlerJob( state == State.NEW, $userId : userId )
    HandlerJob( state == State.RUNNING, userId == $userId )
then
    debug("One handler of the same user is already running: " <u> job.getId() </u> "=>WAITING");
    job.setState(State.WAITING);
    update(job);
end


rule "One job (not an handler) is already running"
when
    job: Job( state == State.NEW, type != "handler" )
    Job( state == State.RUNNING, type != "handler" )
then
    debug("One job (not an handler) is already running: " <u> job.getId() </u> "=>WAITING");
    job.setState(State.WAITING);
    update(job);
end


rule "New job starts running"
salience -100
when
    job: Job( state == State.NEW )
then
    debug("New job starts running: " <u> job.getId() </u> "=>RUNNING");
    job.setState(State.RUNNING);
    update(job);
end
```

* At the start of the file, we define the ```package``` and ```imports``` statements,
* Next, we can define functions that can be used by rules,
** And next, there are all the rules. Some rules define **salience* attribute which indicates the priority of the rule.

#### Example 2
These rules don't allow broadcast jobs to run when import job is running.
```java|title=example2.drl
package com.agf.workflow.server.organiser;
import com.agf.workflow.common.organiser.JobMock;
import com.agf.workflow.common.organiser.Job;
import com.agf.workflow.common.organiser.Job.State;

 rule "import locking export"
 when
    job1: Job( state == State.NEW, type == "broadcast")
    Job( state == State.RUNNING, type == "import")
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


{anchor:How to test rules}
### How to test rules ?
Class ```RuleEngineTestCase``` is available in workflow-server-tests.

<u>Example:</u> this tests the first rule allowing only one job at a time.
```java
public class MyRulesTest extends RuleEngineTestCase {

    @Test
    public void test_onlyOneJobRunning() throws Exception {
        receiveNewJob("job1", "imports");
        receiveNewJob("job2", jobBuilder("broadcast").setDescription("pouet"));

        assertJobRunning("job1");
        assertJobWaiting("job2");

        jobDone("job1");
        assertJobRunning("job2");
    }
}
```


{anchor:Useful links}
### Useful links
http://www.jboss.org/drools/documentation.html
