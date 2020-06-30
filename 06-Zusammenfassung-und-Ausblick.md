## **Ausblick**

Durch die erfolgreiche Implementierung des Minimum Viable Product, kann die Zusammenarbeit im Team an der Hermann Hollerith Center verbessern werden und die Medienbrüche vermindern. Es gibt allerdings immer noch Funktionserweiterungen, die noch eingegangen werden können:

Das Löschen eines erledigten Aufgaben aus der Trello Board Liste erfolgt immer über den Alexa Befehl. Das Produkt könnte automatisiert werden so,dass Task die schon erledigt wurde, automatisch nach einer gewisse Zeit gelöscht werden.

In der Backend Code wurde im Programm der Trello Board Token fest programmiert damit das Programm sich immer mit der vordefinierten Trello Board verlinkt und die Befehle dort ausführt. Das Programm könnte noch erweitern werden so, dass der Auswahl von Trello Board dynamisch erfolgt damit es von verschiedener Anwender nutzbar wird. 

Die Sätze, welche Alexa zur Annahme von befehlen akzeptiert, sind noch limitiert. Der User muss genau der Satz aussprechen damit Alexa versteht was aufgefordert ist. Deswegen ist aus der Nutzer Seite regelmäßig Nutzung notwendig um Erfahrung zu sammeln.

Eine zusätzliche Erweiterung des Produktes, wäre die Möglichkeit Bilder oder Auszeichnungen, die für das Meeting wichtiger waren, aufzunehmen und dies auf das Trello Board hochzuladen.

## **Fazit**
Dank der guten Trello API, Amazon Skills, AWS deployment Dokumentation, war der Aufwand einen funktionierender Entwicklung eines Prototypes ganz überschaubar. Da der Spracheingabe schon vollständig im Echo Gerät behandelt war, müsste man sich nicht darum kümmern.

Folgende Probleme sind bei der test aufgetreten:

Bei der Aufruf der Funktion, könnte nicht mehrere Befehl nacheinander gegeben werden. Bei der dritte Befehl hat uns Alexa aufmerksam gemacht dass Sie der Befehl aus Technischer Grunde nicht ausführen konnte. Um das Verhalten umzugehen, haben wir jedes mal bei neuen Befehl erst mit dem Start Befehl 'öffne das Trello Board' angefangen.