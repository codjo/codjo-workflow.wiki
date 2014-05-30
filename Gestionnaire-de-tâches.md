{excerpt:hidden=true}
_Comment visualiser les tâches effectuées par le serveur ?_
{excerpt}

### Ouverture du Gestionnaire de tâches
Les applications utilisant le plugin ```workflow-gui-plugin``` bénéficient automatiquement d'une icône dans la barre des tâches permettant d'ouvrir le gestionnaire de tâches. Cliquer à nouveau sur l'icône referme la fenêtre.

![Alt attribute text Here](attachments/TaskManagerAction.PNG)

### Composition du gestionnaire de tâches

![Alt attribute text Here](attachments/TaskManagerDescription.png)

### Etat des tâches

| Attente |![Alt attribute text Here](attachments/waiting.gif)
| En cours |![Alt attribute text Here](attachments/running.gif)
| Terminé |![Alt attribute text Here](attachments/done.png)
| Terminé en erreur |![Alt attribute text Here](attachments/failure.png)
| Rejeté |![Alt attribute text Here](attachments/error.png)

### Accéder à un job en test-release

Les jobs sont préfixé par le groupe correspondant a leur état, puis leur index dans la liste.
|| groupe || index || composant
| running | 0 | date
| waiting | 1 | type
| done | ... | description
| |  | initiator
| | | typeIcon
| | n | statusIcon

<u>Exemple</u>:
* date du job 0 : done.1.date
* description du job 3 : waiting.1.description
* initiator du job 2 : running.0.initiato