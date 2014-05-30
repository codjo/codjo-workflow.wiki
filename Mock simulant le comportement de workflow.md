## Description

Cette page explique comment utiliser le mock ```WorkflowSystem``` pour tester.

## Exemples d'utilisation
1. Simulation d'un Job :
```java
story.record().mock(workFlowSystem())
              .simulateJob("job<aJob>((...))")
              .forUser(USER_ID)

story.record().addAction(new AgentContainerFixture.Runnable() {
            public void run() throws Exception {
                (...)
                plugin.start(story.getAgentContainerFixture().getContainer());
                plugin.execute(USER_ID, arguments);
            }
        });

story.execute();
```
1. Simulation d'un job avec planification d'un autre job :
```java
story.record().mock(workFlowSystem())
              .schedule("aJob -> nextJob")
              .then()
              .simulateJob("job<aJob>((...))")
              .forUser(USER_ID)
              .then()
              .simulateJob("job<nextJob>()");

story.record().addAction(new AgentContainerFixture.Runnable() {
            public void run() throws Exception {
                (...)
                plugin.start(story.getAgentContainerFixture().getContainer());
                plugin.execute(USER_ID, arguments);
            }
        });

story.execute();
```
1. Simulation d'un comportement spécifique après réception d'un job :
```java
story.record().mock(workFlowSystem())
              .simulateJob(JOB_DESCRIPTION, new SubStep() {
                  public void run(Agent agent, AclMessage message) throws Exception {
                      ...
                  }
              });
...
story.execute();
```