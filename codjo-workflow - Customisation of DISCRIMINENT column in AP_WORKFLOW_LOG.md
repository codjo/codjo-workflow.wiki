### Introduction
This page describes how to customise the ```DISCRIMINENT``` column in ```AP_WORKFLOW_LOG```.
It can be customised from ```WorkflowServerPlugin.getConfiguration()```.


### Description
By default, the ```DISCRIMINENT``` is completely filled with the beginning of the ```ARGUMENT``` column.
It is possible to customise it according to the ```requestType``` by using a ```Stringifier```.

### Example
```java
workflowServerPlugin.getConfiguration().setDiscriminentStringifier("import", new Stringifier() {
    public String toString(JobRequest jobRequest) {
        return jobRequest.getArguments().get("file");
    }
});
```
