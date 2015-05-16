# Wozu?
Wir benötigen eine persistente Speicherung der Elemente, um ein Warenkorbprinzip zu verwirklichen. Dies bietet uns außerdem die Möglichkeit, den Nutzer über Änderungen bestimmter Veranstaltungen seit seines letzten Besuches der Seite zu informieren.

# Wie?
HTML5 bietet eine einfache Möglichkeit der Speicherung über `localStorage`. Daten können hier in Form von JSON abgespeichert und nach beliebiger Zeit wieder geladen werden.

Objekte können hierdurch aber nicht persistent gespeichert werden. Dies müssen wir so realisieren, dass wir nur die Objektreferenz abspeichern. Dies kann z.B. so aussehen:

``` JSON
{

"testElement" : ["body", "div#page_margins", "div#page", "div#main", "div#col3", "div#col3_content", "div#col3_innen", "div#colNormal", "div#c13", "div#rechtespalte2", "input#persistentStorageTest"]

}
```

Die einzelnen Elemente des Arrays stellen die Elemente dar, denen man folgen muss um zum gewünschten Element zu gelangen. 

Diese Referenz kann zu einem beliebigen Zeitpunkt abgerufen werden und damit auf das eigentliche Objekt geschlossen werden. In Folge kann wieder mit diesem Element gearbeitet werden.