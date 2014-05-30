### Introduction
This page describes how to customise jobs icon in ```TaskManager```.
It can be customised from ```WorkflowGuiPlugin.getConfiguration()```.


### Description
It is possible to customise the icon according to the ```requestType```.

### Example
```java
workflowGuiPlugin.getConfiguration()
   .setTaskManagerJobIcon("control",
                          new ImageIcon(getClass().getResource("/images/job.control.png")));
```
