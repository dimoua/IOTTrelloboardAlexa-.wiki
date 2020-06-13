4. Anwendungsfall

An der Hochschule Reutlingen, ist der Studiengang ‚Services Computing als Berufsbegleitender Studiengang angeboten und durch die Corona Krise müssen alle Vorlesungen online erfolgen. Das physische Treffen von Studenten für Gruppen Arbeit ist zurzeit unmöglich.
 
Diese Situation führt dazu, dass jeder Kurs Teilnehmer bzw. Gruppen Mitglieder seine eigenen Notizen in Bezug auf Aufgabe, die zu erledigen sind, durchführt und am Ende des Tages sind die Informationen in Bezug auf diese Aufgabe Aufteilung/ Abgabe Datum und deren verantwortlicher Inkonsistenz und manchmal auch nicht mehr Aktuell.
Das hat zufolge, dass die Gruppen Arbeit zwischen Studenten nicht immer funktioniert da manche Aufgabe doppelt, zum Teil oder gar nicht durchgeführt werden. Die Zusammen Arbeit Klima im Team und die Ergebnis Noten werden einfach schlecht. Studenten werden Traurig, unmotiviert und könnten daraus auch die Entscheidung treffen das Studium abzubrechen. 

5.	Service Beschreibung 

Die Serviceidee beschäftigt sich mit der automatische einlegen bzw entfernen von Task in der Trello Board, welche über Alexa sprachlich aufgerufen und eingetragen werden kann. Dies erspart dem Anwender bzw. die Berufsbegleitenden Studenten der HHZ, die Tasks manuell einzutragen bzw. zu beschreiben, sich die Abgabe Datum zu merken und das verschafft eine klare Übersicht über die Aufgabe Aufteilung im Team. Da die Aufgabe Liste jederzeit von allen Teilnehmern online greifbar, konsistent ist, werden immer alle Gruppen Mitglieder zeitnah informiert, wenn etwas sich in der Liste geändert bzw. erledigt hat und wer ist dafür verantwortlich. Die Kommunikation im Team ist dadurch erleichtert und verbessert.

#####################################################
Hier muss noch die technische Beschreibung durchgeführt werden
wie z.B.
Hierzu wird ein API verwendet um der Zugriff auf der Google Kalender zu ermöglichen. Die Gewonnen Informationen werden in …

ci dessous commentaire d'Arnaud
Avec l Architecture ci on n'utilise plus botTalk. On utilise plutôt Amazon aws lambda. Donc la même architecture de la fois dernière. Der Nutzer fragt Alexa z.B. was auf seine to do liste steht. Alexa bekommt die Anfrage und leitet weiter an eine aws lambda funktion weiter. Die lambda Funktion nimmt die Anfrage entgegen, macht eine REST Anfrage zu dem Trello Board und schickt das Ergebnis an Alexa zurück. Alexa gibt die Antwort an dem Nutzer weiter.
#############################################################################################

6.  Minimum Viable Product (MVP)

Das MVP beschreibt das zu erreichende Produkt mit den minimalen Anforderungen und Eigenschaften. Unsere minimalen Anforderungen an das Produkt werden mit folgendem Scenario beschrieben:
Alexa soll einen Eintrag in der Trello Board als Task erstellen bzw. auch entfernen , den Status setzen.
Durch das Diktieren eines jeweiligen Task und der Verantwortlicher wird je nachdem eine SCHREIBE, LESE oder Lösche- Methode auf die Datenbank ausgeführt. Dadurch wird der Task in der Trello Board entweder geschrieben,aktualisiert oder gelöscht.

###########################################################
muss man noch ergänzen wie z.B.
 
Durch diktieren eines Fach Bezeichnung wird ein LESE- Methode auf der Datenbank ausgeführt. Dadurch wird die neuen Termine Informationen ausgelesen. Nachdem die neuen Termine Informationen in die Datenbank ausgelesen wurden, wird der Vorgang durch Alexa bestätigt. Falls es Änderungen an den Termin stattgefunden haben, wird diese Meldung ausgegeben.
##################################################

7.	Value Proposition Canvas.

Das Value Proposition Canvas von Ostenwalder wurde in dieses Projekt eingesetzt um die Bedürfnisse der Nutzer zu identifizieren und die entsprechende Lösung vorzuschlagen um seine Schmerzen zu linden.
Das Value Proposition Canvas ist in zwei Bereiche eingeteilt: auf der rechten Seite wird das Kundensegment ausgewählt und auf der linken Seite wird die Value Proposition gegenüber detailliert dargestellt. 


