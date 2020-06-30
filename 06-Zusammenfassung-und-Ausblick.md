## **Ausblick**

Durch die erfolgreiche Implementierung des Minimum Viable Product, kann die Zusammenarbeit im Team an der Hermann Hollerith Center verbessern werden und die Medienbrüche vermindern. Es gibt allerdings immer noch Funktionserweiterungen, die noch eingegangen werden können:

Das Löschen eines erledigten Aufgaben aus der Trello Board Liste erfolgt immer über den Alexa Befehl. Das Produkt könnte automatisiert werden so,dass Task die schon auf die Liste "erledigt" stehen nach einer gewisse Zeit automatisch gelöscht werden. 

In der Backend Code wurde im Programm der Trello Board Token fest programmiert damit das Programm sich immer mit der vordefinierten Trello Board verlinkt und die Befehle dort ausführt. Das Programm könnte noch erweitern werden so, dass der Auswahl von Trello Board dynamisch erfolgt damit es von verschiedener Anwender nutzbar wird. 

Die Sätze, welche Alexa zur Annahme von Befehlen akzeptiert, sind noch limitiert. Der User muss genau der Satz aussprechen damit Alexa versteht was aufgefordert ist. Deswegen ist aus der Nutzer Seite regelmäßig Nutzung notwendig um Erfahrung zu sammeln.

Eine zusätzliche Erweiterung des Produktes, wäre die Möglichkeit Bilder oder Auszeichnungen, die für das Meeting wichtiger waren, aufzunehmen und dies auf das Trello Board hochzuladen.

Im rahmen unsere Entwicklung wurde nicht die Exception Fälle gehändelt.


## **Fazit**
Es war ein interessantes und umfangreiches Projekt, welches mit der Hilfe von guten Trello API, Amazon Skills, AWS deployment Dokumentationen vollständig realisierbar war.Der Aufwand einen funktionierender Prototypes Entwicklung war ganz überschaubar im Gegensatz zu was wir uns vorgestellt haben. Da der Spracheingabe schon vollständig im Echo Gerät behandelt wurde und die Darstellung von Board im Trello bereitstand, musste man sich nicht bei der Anwendungsentwicklung darum kümmern.

Folgende Probleme sind bei der Testphase aufgetreten:

Bei dem Aufruf der Funktion, konnte nicht mehrere Befehl nacheinander gegeben werden. Bei der dritte Befehl hat uns Alexa aufmerksam gemacht, dass Sie auf einen internen Fehler gestoßen ist und der Befehl aus Technischer Gründe nicht ausgeführt werden konnte. Um das Verhalten umzugehen, haben wir für das Demo Vorführung jedes mal bei neuem Befehl erst mit dem Start Befehl 'öffne das Trello Board' angefangen.

Die Ausführung von Befehlen waren "Case Sensitive" d. h. das Programm hat auf groß ein Klein Schreibung geachtet und dies besonders bei der Verschiebung eines Aufgabe von einer Liste zu eine andere. Beim auflisten von Aufgabe zum Beispiel kam das Problem nicht vor.

Einige Aufgaben Bezeichnungen oder Abkürzungen hat Alexa nicht oder nur sehr schwer verstanden. Es könnte auch unter anderen an der Aussprache liegen. An der Stelle besteht noch einen Bedarf in der Richtung Artificial Intelligence wo Alexa so trainiert wird so, dass Sie in der Lage sein wird zu interpretieren was der Anwender gemeint hat.

Da in der Programmierung die Exzeption nicht explizit gehandelt wurden, wusste Alexa nicht in solche Fälle was Sie machen muss wenn ein Befehl zum beispiel nicht vollständig abgeben wurde.