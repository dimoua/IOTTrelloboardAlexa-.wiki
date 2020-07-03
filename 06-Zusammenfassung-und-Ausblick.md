## **Ausblick**

Durch die erfolgreiche Implementierung des Minimum Viable Product, kann die Zusammenarbeit im Team an der Hermann-Hollerith-Center verbessern werden und die Medienbrüche werden vermindert. Es gibt allerdings immer noch Funktionserweiterungen, welche noch umgesetzt werden können:

    Das Löschen einer erledigten Aufgabe aus der Trello Board Liste erfolgt immer über den Alexa Befehl. Das Produkt könnte automatisiert werden, so dass 
    Tasks die bereits auf der Liste als "erledigt" stehen nach einer gewisse Zeit automatisch gelöscht werden.

    Im Backend Code wurde im Programm der Trello Board Token fest einprogrammiert damit sich das Programm immer mit dem vordefinierten Trello Board 
    verlinkt und die Befehle dort ausführt. Das Programm könnte zudem noch erweitern werden, dass die Auswahl von Trello Board dynamisch erfolgt. Dadurch 
    wäre dies von verschiedenen Anwendern nutzbarer.

    Die Sätze, welche Alexa zur Annahme von Befehlen akzeptiert, sind noch limitiert. Der User muss genau der Satz aussprechen damit Alexa versteht was 
    aufgefordert ist. Deswegen ist Anwendersicht eine regelmäßige Nutzung erforderlich, um Erfahrung zu sammeln.

    Eine zusätzliche Erweiterung des Produktes, wäre die Möglichkeit Bilder oder Auszeichnungen, die für das Meeting wichtiger waren, aufzunehmen und 
    dies auf das Trello Board hochzuladen.

    Im Rahmen unsere Entwicklung wurde keinerlei Exception Handling berücksichtigt.



## **Fazit**
Es war ein interessantes und umfangreiches Projekt, welches mit der Hilfe von guten Trello API, Amazon Skills, AWS deployment Dokumentationen vollständig realisierbar wurde. Der Aufwand einen funktionierender Prototypes Entwicklung war überschaubar im Gegensatz, zu dem wir uns vorgestellt haben. Da die Spracheingabe schon vollständig im Echo Gerät integriert ist und die Darstellung von Board im Trello bereitstand, musste man sich hierzu nicht bei der Anwendungsentwicklung kümmern.

Folgende Probleme sind bei der Testphase aufgetreten:

Bei dem Aufruf der Funktion, konnte nicht mehrere Befehle nacheinander eingegeben werden. Beim dritten Befehl hat uns Alexa aufmerksam gemacht, dass Sie auf einen internen Fehler gestoßen ist und der Befehl aus Technischer Gründe nicht ausgeführt werden konnte. Um das Verhalten umzugehen, haben wir für das Demo Vorführung jedes Mal bei neuem Befehl erst mit dem Start Befehl 'öffne das Trello Board' angefangen.

Das Ausführung von Befehlen ist "Case Sensitive" d. h. das Programm hat auf groß ein Klein Schreibung geachtet und dies besonders bei der Verschiebung eines Aufgabe von einer Liste zu eine andere. Bei der Auflistung von Aufgabe zum Beispiel kam das Problem nicht vor.

Einige Aufgaben Bezeichnungen oder Abkürzungen hat Alexa nicht oder nur sehr schwer verstanden. Es könnte auch unter anderen an der Aussprache liegen. An der Stelle besteht noch einen Bedarf in der Richtung Artificial Intelligence durch die Alexa trainiert wird , dass Sie in der Lage sein wird zu interpretieren was der Anwender gemeint hat.

Da in der Programmierung die Exzeption nicht explizit gehandelt wurden, wusste Alexa nicht was Sie in solchen Fällen zu tun hat, wenn ein Befehl zum Beispiel nicht vollständig abgeben wurde.
