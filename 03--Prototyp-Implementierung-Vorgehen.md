Alexa Skill ist das Spracherlebnis des Cloud-basierten Sprachdienstes von Amazon Alexa, das die Interaktion zwischen Benutzern und Alexa-Geräten und ihren Diensten übernimmt. Alexa-Skill verwendet normalerweise AWS Lambda-Funktionen oder REST-API-Webdienste als Backend, um Interaktionslogik bereitzustellen.

In diesem Kapitel wird kurz beschrieben, wie eine solche Alexa-Funktion und ihr Backend für AWS Lambda-Funktionen erstellt werden können. Voraussetzungen sind Konten, die in Amazon Developer Console und AWS Management Console erstellt wurden.

# **Frontend Entwicklung**

## **Erstellung des Skills in Alexa developer Console**

Um ein Skill in Alexa Developer Konsole erstellen zu können, wurde uns ein Amazon Konto vom Herman Hollerith Zentrum zur Verfügung gestellt. Sobald mit dem Amazon Konto erfolgreich angemeldet worden ist, musst der Reite "Skills" augewählt werden. Ein Fenster wird aufgemacht mit der Aufforderung, einen Skillnamen und eine Sprache einzugeben.

![0](https://user-images.githubusercontent.com/62958158/87520638-8a358480-c683-11ea-8443-585eda068c2d.JPG)

Nach entsprechender Eingabe kann auf "Create Skill" gedrückt werden.

![create_skill_1](https://user-images.githubusercontent.com/62958158/87520852-d385d400-c683-11ea-9942-f8f98321bb5e.JPG)


Vor der vollständigen Erstellung des Skills, wird darum gebeten ein Template auszuwählen, welches zu seinem Skill hinzugefügt wird.


![create_skill_2](https://user-images.githubusercontent.com/62958158/87523982-e6020c80-c687-11ea-9dd1-de9822539a03.JPG)


Für unseren Prototyp wurde **"Hello Word Skill"** verwendet und nach einem Klick auf **"continue with template"** Button, wurde der Skill erfolgreich erstellt.
Dazu wird direkt zum Dashboard weitergeleitet wo das **"skill invocation name"** eingegeben werden kann.
Das **"skill invocation name"** ist der name mit dem das Skill angetriggert wird. Wir haben uns entschieden das Skill mit dem Namen **"mein trello Board"** anzutriggern.

![6](https://user-images.githubusercontent.com/62958158/87524108-0f229d00-c688-11ea-8ac0-1e29d70818c6.JPG)


Als nächstes werden die **"Intent"** definiert. Die **"Intent" sind Handler**, die verwendet werden können für die Anfrage an **"mein trello board"** Skill.

Es wurden vier Händler definiert:

      ListTasktIntent
      AssignTaskIntent
      DeleteTaskIntent
      MoveTaskIntent

**ListTasktIntent**

Im ListTasktIntent wird die Aufgabenlaufleistungsanfrage entgegen genommen und an die Lambda Funktion weitergeleitet. Der eingegebene Parameter hier ist **der Name der Trello List**. Dazu wurde auch das Utterance definiert. Unter Utterance versteht man eine Beispielfrage, welche an Alexa gestellt wird, um diesen Händler zu starten. Für unsere Implementierung wurde die folgende Frage als Utterance definiert: **Was steht als Aufgaben auf {list}**.

**AssignTaskIntent** 

Im AssignTaskIntent wird die Zuweisungsanfrage entgegen genommen. Das Utterance wurde wie folgt dargestellt:**weise {task} von der Liste {list} an {username}** zu. Der Parameter {task} kann mit der Benennung der Trello Board Task ersetzt werden und der Parameter {list} kann mit dem Listennamen ersetzt werden, wo der Task sich befindet. Mit dem {username} ist der Trello Nutzer, dem die Aufgabe zugewiesen wird, gemeint.

**DeleteTaskIntent**

Dieses Intent wird verwendet als Handler um die Entfernung einer Aufgabe von einer Liste zu ermöglichen. Das Utterance wurde wie folgt definiert: **entfern {task} von {list}**.

**MoveTaskIntent**

Unter der MoveTaskIntent, wird eine Aufgabe von einer Liste in eine andere verschoben. Das Utterance ist: **{setzte} task auf {list}**

Nach erfolgreicher Erstellung des Skills, wird nun die Lambda Funktion erstellt. Die lambda Funktion wird eine Anfrage vom Alexa Skill bekommen und daraus einen REST Aufruf auf die Trello Board durchführen und die Rückmeldung an das Skill zurückschicken.

## **Erstellung der lambda Funktion.**

Um die Lambda Funktion in der Amazon AWS Konsole zu erstellen, wurde ein AWS educative Konto verwendet. Der Zugriff auf das AWS educative Konto wird gewährt in dem sich mit Hilfe eines User und Password angemeldet wird. Nach erfolgreicher Anmeldung wird das Lambda als Service ausgewählt.


![aws_1](https://user-images.githubusercontent.com/62958158/87552262-bc5ddb00-c6b1-11ea-822f-66842f2e7358.JPG) 


Es wird ein neues Fenster geöffnet. In diesem Fenster wird auf "create function" geklickt.


![aws_2](https://user-images.githubusercontent.com/62958158/87553347-1f03a680-c6b3-11ea-8bb5-1bff53e0c3d6.JPG)


Es öffnet sich ein Fenster, wo der Funktionsname und das Java Runtime Environment(JRE) angegeben werden. Als Runtime wurde Java JRE 11 verwendet.


![aws_3](https://user-images.githubusercontent.com/62958158/87553722-8de0ff80-c6b3-11ea-85fb-f7cba172a41d.JPG)


Mit dem Klick auf "Create function" wird die Funktion erstellt.


![aws_6](https://user-images.githubusercontent.com/62958158/87554049-edd7a600-c6b3-11ea-965f-c8e91f58116d.JPG)


Um die Funktion an das Alexa Skill zu binden, wird auf "trigger" geklickt.


![aws_7](https://user-images.githubusercontent.com/62958158/87554100-0051df80-c6b4-11ea-8c91-c2626f17f736.JPG)


Dann wird als Trigger Alexa Skill Kit ausgewählt. Im Feld Skill wird die Skill-ID vom oben definierten Skill eingegeben und mit "add" bestätigt.


![aws_8](https://user-images.githubusercontent.com/62958158/87554635-a7cf1200-c6b4-11ea-9607-54af139e07d7.JPG)


Danach wird der Java Händler konfiguriert. Dieser Händler ist die Hauptklasse, die gestartet wird, wenn die Funktion getriggert ist.
Zum Schluss wird das Java Programm als JAR-Datei hochgeladen.


![aws_9](https://user-images.githubusercontent.com/62958158/87554792-dea52800-c6b4-11ea-8e76-920c100cc0bd.jpg)


![aws_10](https://user-images.githubusercontent.com/62958158/87554712-c2a18680-c6b4-11ea-8762-0816ccf178dd.JPG)



# **Backend Entwicklung**

Für die Entwicklungswerkzeuge für die Umgebung, wurde das Maven verwendet. Maven ist ein Build-Management-Tool der Apache Software Foundation, das auf Java basiert. Es kann insbesondere zum Erstellen und Verwalten standardisierter Java-Programme verwendet werden.
Mit diesem Tool kann die resultierende Jar-Datei gebaut werden, welche in Lambda hochgeladen wird. In folgenden werden die Architekturen und die benötigten Bibliotheken für das Backend beschrieben.

## **Bibliotheke**


![2020_07_16_15_44_19_Backend docx_Geschützte_Ansicht_Word](https://user-images.githubusercontent.com/62958158/87678540-5fc6f280-c77b-11ea-9b6f-2dae5c05fb4e.png)


Kurzbeschreibung der Abhängigkeiten:
      
     Ask-sdk sind Alexa-Skills-Komponenten (einschließlich DynaboDb-Datenbankabhängigkeiten, Unterstützung
     für AWS Lambda- und Apache-Clients) und Kernprotokollierungskomponenten. Bei der Protokollierung fehlt 
     jedoch die Protokollierungskomponente, die die nächste Abhängigkeit vollständig ausfüllt.

     unirest-java, Unirest ist eine schlanke HTTP-Client-Bibliothek von Mashape.


## **Architektur**

Für die Umsetzung der Architektur, wurden der RequestHandler und das Trello API verwendet.

### **RequestHandler**

Der RequestHandler ist der Code, der für die Ausführung von Vorgängen für eine oder mehrere Arten eingehender Anforderungen (Intent) verantwortlich ist. Je nach Anwendungsfall gibt es einen RequestHandler.

**LaunchRequestHandler**

Es werden Fälle behandelt, in denen Alexa-Skills angefordert werden ohne, dass ein bestimmtes Intent angegeben wird.

**StreamHandler**

Die Verschiedenen Handler werden durch diesen erzeugt.

**FallBackIntentHandler**

Dieser Handler dient dazu die Fehlersituationen abzufangen, wenn das Skill Beispielweise den Befehl nicht ganz genau verstanden hat. 

**CancelAndStopIntentHandler**

Bei dem Aufruf dieses Handlers, wird die Anwendung beendet.

**HelpIntentHandler**

Dieser Handler bietet die nötige Untertützung bei der Bedienung.

### **Trello API**
Trello bietet eine einfache RESTful-Web-API (hier dokumentiert), bei der jeder Ressourcentyp (z. B. eine Karte, ein Board oder ein Mitglied) eine URI(Universal Resource Identifier) hat, mit dem interagiert wird. Wenn beispielsweise die API verwendet werden sollte, um Informationen zum Trello-Board abzurufen, kann der Aufbau der URIs wie folgt aussehen: https://api.trello.com/1/boards/<board-id>.

     Alle API Anfragen gehen über https://api.trello.com
     Der /1 path der URI ist die API Version.
     Der /boards Teil bedeutet, dass die Anfrage zum Trello Board geschickt wird
     <board-id> ist die Identifikation des Boards an welches die Anfrage geschickt wird.

Ergänzend zur URI wird ein Anwendungsschlüssel gebraucht, um auf das Trello-Board zugreiffen zu können. Der Anwendungsschlüssel lässt sich generieren, indem sich bei Trello angemeldet und dann https://trello.com/1/appKey/generate besucht wird.
Bei Anforderungen an Trello, kann je nach Resourcen-Typ die URI wie folgt ausehen: https://api.trello.com/1/board/<board-id>?key=<Anwendunschlüssel>.


![2020_07_16_15_43_27_Fotos](https://user-images.githubusercontent.com/62958158/87678553-63f31000-c77b-11ea-966c-8c77a9d3d318.png)


