## Installation

Cette page décrit comment installer et configurer la librairie de workflow dans votre application.

### Configuration datagen
Inclusion de la définition ```datagen``` du module dans le ```pom.xml``` du projet
```xml
<build>
  <plugins>
    <plugin>
      <groupId>net.codjo.maven.mojo</groupId>
      <artifactId>maven-datagen-plugin</artifactId>
      <configuration>
        <includes>
          <include>
            <groupId>net.codjo.workflow</groupId>
            <artifactId>codjo-workflow-server</artifactId>
            <classifier>datagen</classifier>
          </include>
          ...
        </includes>
      </configuration>
    </plugin>
  </plugins>
</build>
```

### Configuration SQL

Il ne faut pas oublier de mettre les grants sur les tables de configuration : 
{noformat}
grant select, insert, delete, update, references on AP_WORKFLOW_LOG to ...
{noformat}

### Configuration serveur
Déclaration de la dépendance dans le ```pom.xml``` du projet
```xml
<dependency>
    <groupId>net.codjo.workflow</groupId>
    <artifactId>codjo-workflow-server</artifactId>
</dependency>
```
Installation du plugin
```java
import net.codjo.workflow.server.plugin.WorkflowAuditServerPlugin;
import net.codjo.workflow.server.plugin.WorkflowServerPlugin;
...
ServerCore server = new ServerCore();
...
server.addPlugin(WorkflowServerPlugin.class);
server.addPlugin(WorkflowAuditServerPlugin.class);
...
```

### Configuration client
Déclaration de la dépendance dans le ```pom.xml``` du projet
```xml
<dependency>
    <groupId>net.codjo.workflow</groupId>
    <artifactId>codjo-workflow-gui</artifactId>
</dependency>
```

Installation du plugin
```java
import net.codjo.workflow.gui.plugin.WorkflowAuditGuiPlugin;
import net.codjo.workflow.gui.plugin.WorkflowGuiPlugin;
...
MadGuiCore gui = new MadGuiCore();
...
gui.addPlugin(WorkflowGuiPlugin.class);
gui.addPlugin(WorkflowAuditGuiPlugin.class);
...
```

Dans le ```menu.xml```: 
```
<menu plugin="net.codjo.workflow.gui.plugin.WorkflowAuditGuiPlugin" actionId="WorkflowLogAction"/>
<menu plugin="net.codjo.workflow.gui.plugin.WorkflowGuiPlugin" actionId="ConsoleAction"/>
```
