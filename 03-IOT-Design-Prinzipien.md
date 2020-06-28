## **IOT Kommunikation bei Amazon Echo**

Bei Alexa besteht weniger Möglichkeiten eigenen Code auszuführen. Aus diesem Grund wird beim Aufruf eines Skills die Ausführung auf AWS Lambda per Funktionsaufruf gestartet. AWS Lambda kann über der REST API Funktionen auf dem Web basierte Online Trello Tool aufrufen und über der POST bzw. GET,PUT oder DELETE Methode der Befehl Ausführung und die entsprechende Rückmeldung über der REST API an dem Student wiedergeben. 


![WhatsApp Image 2020-06-09 at 14 11 13](https://user-images.githubusercontent.com/62958158/85234341-fdddcc00-b40c-11ea-968e-ba7dd9a199a9.jpeg)



## **Design Prinzipien**

Unter der Design Prinzipien muss sichergestellt werden, dass die existierende Protokolle bzw. Verhalten auf Computersysteme transferiert werden soll, die Technologie soll auf der selbe Art und Weise wie ein Benutzer interagieren und die Hintergrund Prozesse automatisiert.

Im folgenden werden drei Prinzipien in Bezug auf unserer Produkt dargestellt und validiert
 
### **Unsichtbarkeit („invisibility“)**

Dieser IOT Prinzip bezieht sich auf der Tatsache, dass die Technologie im Hintergrund arbeitet. Der Einsatz von zusätzliche separate Technologien zum Objekt wie z.B. ein Separate Gui wird nicht vorgesehen.Die eingesetzte Technologie und Infrastruktur bei Amazo Echo ist unsichtbar. Somit wird nicht den Eindrück bei dem End User erweckt, dass andere Komponenten für die Services Abfrage ins spielt kommen. Bezüglich unserer Produkt wird Zum Beispiel eine Aufgabe auf der Trello Board nach Anfrage auf erledigt gesetzt ohne dass der User der Validierung Vorgang der Anfrage merkt.

### **Manueller Vorrang („manual override“)**

Unter dem manueller Vorrang versteht man, dass die Intervention des Anwenders zu eine automatische Überschreibung den Einstellungen führen kann.
Es muss vom System erkannt und zugelassen werden.Bei der Amazon Echo kann über einen Kopf die Sprachsteuerung gänzlich abgeschaltet werden. Diese Abschaltung wirkt direkt auf die sieben eingebaute Mikrofone ohne weitere Hersteller seitige Eingriffsmöglichkeit.

### **Rückkopplung: (Feedback)**

Unter der Rückkopplung muss der Systemzustände berücksichtigt werden d.h. die Unsichtbarkeit darf nicht soweit gehen, dass es nicht mehr nachvollziehbar ist. Eine Balance zwischen unsichtbare Technologie und die Nachvollziehbarkeit des Systemverhaltens muss weiterhin bestehen. Amazon Echo wird immer im Dialog Modus gestellt. Das bedeutet, dass der User eine Anfrage an das Gerät stellt, das Gerät bearbeitet die Anfrage wie Z.b eine neue Aufgabe in der Trello Board Liste einzutragen und gibt die entsprechende Antwort zurück.

## **Medienbrüche**
Die Medienbrüche entstehen wenn man bei der Verarbeitung den Daten von digitalen in die physikalische Welt wechselt. Das könnte unten anderem in unserem Fall sein wenn z.B. Teamarbeit Reports, Task und deren Status manuell von Studenten eingetippt werden müssen. Das führt zu Zeit Verschwendung und es Kostet Geld.
Dieser Medienbrüche verlangsamen generell der Verarbeitungsprozesse für Information deren Inhalte und vermindert sogar deren Qualität. Somit führen die Übermittlung am meisten zu Fehler.

### **Das Fleischformel**

Laut E Fleisch können die Logik von IOT Geschäftsmodellen als Hybride Lösungen physischer Produkte und digitaler Services betrachtet werden.

Die folgende Abbild zeigt wie das Formel für unsere Produkt dargestellt werden kann.

![2020_06_26_17_32_27_Lautsprecher docx_Word](https://user-images.githubusercontent.com/62958158/85874594-2847d480-b7d3-11ea-9225-9ba3f517f22c.png)




Während Online Gruppen Arbeit werden viele Informationen ausgestaucht. Diese Informationen werden per Sprache, per Email, auf Papier oder als elektronische Datei übermittelt. Es kommt aber immer mal wieder vor dass die Informationen die über Sprache ausgetauscht werden, müssen noch per Email oder in Papier Form erfasst werden. Diese Schritte repräsentiert ein Medienbrüche, die durch unsere Anwendung vermindern wird.
Durch unserer Anwendung, werden sprachgesteuert Befehl an Alexa über das Amazon ECHO übergeben wie z.B Beispiel  die zu erledigend Aufgabe aus der Trello Board zu Listen, die Anfrage wird verarbeitet indem alle Information aus der Trello Board Liste ausgelesen werden und als Antwort an der End User übergeben.
Mit der oben beschriebene Scenario wird hier keine Manuelle Eingriff des End Users damit er an den benötigten Information herankommt.
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
4.1 IOT KOMMUNIKATION
Fügen Sie eine Skizze mit den involvierten Netzwerken und Gateways ein.

4.2 LEITFRAGEN DES HACKATHONS

Wie ist die Einbettung von Smart Object Computern in dem Projekt realisiert?
 Erläutern Sie das Konzept der Einbettung allg. und zeigen Sie dann wie dies in Ihrem Projekt
realisiert ist.

Wie sind IoT Design Prinzipien umgesetzt?
 Diskutieren Sie die Design Prinzipien Unsichtbarkeit, manueller Vorrang, Feedback in Ihrem
Projekt

Welche Medienbrüche werden durch eingebettete digitale Services gemindert?

 Starten Sie mit der Fleisch-Formel

 Identifizieren Sie mind. Einen wesentlichen Medienbruch (= das durch Ihre Anwendung zu
lösende Problem)

 Wie wurde der Medienbruch gemindert?
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++