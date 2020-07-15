## **Erstellung des Skills in Alexa developer Console**

Um dem Skill in Alexa Developer Konsole zu erstellen, wurde uns ein Amazon Konto von dem Herman Hollerith Zentrum zur Verfügung gestellt. Sobald man mit der Amazon Konto erfolgreich angemeldet ist, musste er der Reite "Skills" auswählen. Es öffnete sich ein Fenster, wo der Skillname und Sprache aufgefordert sind.

![0](https://user-images.githubusercontent.com/62958158/87520638-8a358480-c683-11ea-8443-585eda068c2d.JPG)

Nach entsprechende Eingabe kann der Anwender auf "Create Skill" drücken.

![create_skill_1](https://user-images.githubusercontent.com/62958158/87520852-d385d400-c683-11ea-9942-f8f98321bb5e.JPG)

Vor der vollständigen Erstellung des Skills, wird der Anwender gebeten ein Template auszuwählen, welches zu seinem Skill hinzugefügt wird.

![create_skill_2](https://user-images.githubusercontent.com/62958158/87523982-e6020c80-c687-11ea-9dd1-de9822539a03.JPG)

Für unseren Prototyp wurde **"Hello Word Skill"** verwendet und nach einem Klick auf **"continue with template"** Button, wurde der Skill erfolgreich erstellt.
Dazu wir der Anwender direkt zu den Dashboard weitergeleitet wo er das **"skill invocation name"** eingeben kann.
Das **"skill invocation name"** ist der name mit denen der Skill angetriggert wird. Wir haben uns entschieden der Skill mit dem Name **"mein trello Board"** anzutriggern.

![6](https://user-images.githubusercontent.com/62958158/87524108-0f229d00-c688-11ea-8ac0-1e29d70818c6.JPG)

Als nächstes werden die **"Intent"** definiert. Die **"Intent" sind Handler **, die verwenden werden für die Anfrage an **"mein trello board"** Skill.

Es wurde vier Händlers definiert:

      ListTasktIntent
      AssignTaskIntent
      DeleteTaskIntent
      MoveTaskIntent
