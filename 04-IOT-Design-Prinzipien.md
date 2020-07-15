## **IOT Kommunikation bei Amazon Echo**

Bei Alexa besteht wenig Möglichkeiten eigenen Code auszuführen. Aus diesem Grund wird beim Aufruf eines Skills die Ausführung auf AWS Lambda per Funktionsaufruf gestartet. AWS Lambda kann über die REST API-Funktionen auf dem Web basierte Online Trello Tool aufrufen und über der POST bzw. GET, PUT oder DELETE Methode der Befehl Ausführung und die entsprechende Rückmeldung über der REST API an dem Student wiedergeben.


![WhatsApp Image 2020-06-09 at 14 11 13](https://user-images.githubusercontent.com/62958158/85234341-fdddcc00-b40c-11ea-968e-ba7dd9a199a9.jpeg)



## **Design Prinzipien**

Unter der Design Prinzipien muss sichergestellt werden, dass die existierenden Protokolle bzw. Verhalten auf Computersysteme transferiert werden soll, die Technologie soll auf der gleichen Art und Weise wie ein Benutzer interagieren und die Hintergrund Prozesse automatisiert.

Im Folgenden werden drei Prinzipien in Bezug auf unserem Produkt dargestellt und validiert.

 
### **Unsichtbarkeit („invisibility“)**

Dieser IOT Prinzip bezieht sich auf der Tatsache, dass die Technologie im Hintergrund arbeitet. Der Einsatz von zusätzlichen separaten Technologien zum Objekt, wie z.B. ein Separate Gui wird nicht vorgesehen. Die eingesetzte Technologie und Infrastruktur bei Amazo Echo ist unsichtbar. Somit wird nicht den Eindruck bei dem End User erweckt, dass andere Komponenten für die Services Abfrage ins spielt kommen. Bezüglich unseres Produkts wird Zum Beispiel eine Aufgabe auf der Trello Board nach der Anfrage auf erledigt gesetzt ohne dass der User etwas von dieser „Anfrage“ mitbekommt.

### **Manueller Vorrang („manual override“)**

Unter dem manuellen Vorrang versteht man, dass die Intervention des Anwenders zu einer automatischen Überschreibung den Einstellungen führen kann. Es muss vom System erkannt und zugelassen werden. Bei der Amazon Echo kann über einen Kopf die Sprachsteuerung gänzlich abgeschaltet werden. Diese Abschaltung erfolgt direkt über die sieben eingebauten Mikrofone, ohne weitere Eingriffsmöglichkeit.

### **Rückkopplung: (Feedback)**

Unter der Rückkopplung muss der Systemzustände berücksichtigt werden d.h. die Unsichtbarkeit darf nicht tief von statten gehen, dass es nicht mehr nachvollziehbar ist. Eine Balance zwischen unsichtbare Technologie und die Nachvollziehbarkeit des Systemverhaltens muss weiterhin bestehen. Amazon Echo wird immer im Dialog Modus gestellt. Das bedeutet, dass der User eine Anfrage an das Gerät stellt, das Gerät bearbeitet die Anfrage wie Z.b eine neue Aufgabe in der Trello Board Liste einzutragen und anschließend die entsprechende Antwort wieder zurückzugeben.

## **Medienbrüche**
Die Medienbrüche entstehen, wenn man bei der Verarbeitung den Daten von digitalen in die physikalische Welt wechselt. Das könnte unter anderem in unserem Fall sein, wenn z.B. Teamarbeit Reports, Task und deren Status manuell von Studenten eingetippt werden müssen. Das führt einerseits zur Zeit Verschwendung und es kostet unnötig Geld. 
Diese Medienbrüche verlangsamen generell der Verarbeitungsprozesse für Information deren Inhalte und vermindert sogar deren Qualität. Somit führen die Übermittlung am meisten zu Fehler.

### **Das Fleischformel**

Laut E Fleisch können die Logik von IOT Geschäftsmodellen als Hybride Lösungen physischer Produkte und digitaler Services betrachtet werden.

Das folgende Abbild zeigt wie das Formel für unsere Produkt dargestellt werden kann.


![2020_06_29_11_51_39_Lautsprecher docx_Word](https://user-images.githubusercontent.com/62958158/86011041-80254c00-ba1c-11ea-9af0-77a6b47a5a50.png)




Während Online Gruppen Arbeiten werden viele Informationen ausgestaucht. Diese Informationen werden per Sprache, per E-Mail, auf Papier oder als elektronische Datei übermittelt. Es kommt aber immer wieder vor, dass die Informationen, die über Sprache ausgetauscht werden, müssen noch per E-Mail oder in Papier Form erfasst werden. Diese Schritte repräsentiert ein Medienbruch, die durch unsere Anwendung vermindern werden sollen. Durch unsere Anwendung, werden sprachgesteuert Befehl an Alexa über das Amazon ECHO übergeben, wie z.B. Beispiel die zu erledigend Aufgabe aus dem Trello Board zu Listen, die Anfrage wird verarbeitet indem alle Information aus der Trello Board Liste ausgelesen werden und als Antwort an der End User übergeben. 
Mit dem oben beschriebenen Scenario ist somit kein manuelles eingreifen des End Users nötig, um an die benötigten Informationen heranzukommt.



