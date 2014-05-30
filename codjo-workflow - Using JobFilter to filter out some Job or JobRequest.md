### Configuration
A new ```JobFilter``` is registered on the ```WorkflowServerPlugin``` configuration. A priority integer orders chaining.

For example:
```
    workflowServerPlugin.getConfiguration().registerJobFilter(new NotificationFilter(), 10);
```

### Implementation
```JobFilter``` defines two methods to be overridden in custom implementations:
```
    public boolean filter(JobRequest jobRequest)

    public boolean filter(Job job)
```

These two methods returns ```TRUE``` if the workflow should be filtered out (not displayed) from the task manager window _and_ from the workflow log window.

```JobFilter``` objects can be chained, therefore implementation of these two methods should call chained objects to compute their own return value. For example:
```
    public boolean filter(JobRequest jobRequest) {
        return HandlerJobRequest.HANDLER_JOB_TYPE.equals(jobRequest.getType())
               || (null != nextFilter && nextFilter.filter(jobRequest));
    }
```
