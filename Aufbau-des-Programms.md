### js
- init.js
	- Dies ist der Einstiegspunkt für das Programm
- helper/*
	- Dort befindet sich die Logik des Programms
- libs/*
	- Dort liegen alle eingebundenen Bibliotheken
- inject/*
	- Dort liegen alle in die Seite eingefügten Elemente (Buttons, etc)

#### helper
- calHelper.js
	- bietet Funktionen zum Bauen einer *.ics Datei
- download.js
	- bietet Funktionen zum Download einer Datei
- fixDiv.js
	- entfernt die nervige fixe Höhe eines Divs, damit die Fenstergröße voll ausgenutzt werden kann
- getData.js
	- bietet Funktionen zum Auslesen der Informationen
- misc.js
	- bietet sonstige kleine Hilfsfunktionen
- parseDate.js
	- parsed Datum und Zeiten
- storage.js
	- bietet Funktionen zum Speichern und Laden von Informationen in und aus dem localStorage

#### inject
- borders.js
	- fügt Rahmen zu den Elementen hinzu und bietet die Logik für die Darstellung zuletzt aktualisierter Veranstaltungen
- buttons.js
	- fügt Buttons + deren Logik ein
- identifier.js
	- falls Elemente keine ID besitzen, erzeugt es eine ID und weist sie den Elementen zu
- selection.js
	- bietet die Logik für die Selektion von Veranstaltungen
- selectionBox.js
	- erzeugt die Sidebar (=Warenkorb)