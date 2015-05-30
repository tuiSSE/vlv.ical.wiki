attach:
URL-Adresse eines Dokuments mit näheren Informationen zum Event, etwa in der Form <a href="URL" itemprop="attach">…</a>

location:
Veranstaltungsort

summary:
Überschrift, Titel, Zusammenfassung des Events

dtstart:
Start der Veranstaltung

dtend:
Ende der Veranstaltung

duration:
Dauer der Veranstaltung

url:
URL-Adresse im Zusammenhang mit dem Event



Beispiel

vEvent-Beispiel
BEGIN:VCALENDAR
VERSION:2.0
BEGIN:VEVENT
DTSTART:20110422
DTEND:20110422
SUMMARY:Wochentag
END:VEVENT
END:VCALENDAR


Der gesamte Kalendereintrag wird durch BEGIN:VCALENDAR eingeleitet und durch END:VCALENDAR abgeschlossen. Durch BEGIN:VEVENT bzw. END:VEVENT wird das Subset für die Kerndaten markiert.
Terminanfang und -ende werden durch DTSTART bzw. DTEND definiert.
Wenn es für einen Termin einen Veranstaltungsort gibt, kann dieser durch LOCATION angegeben werden.
SUMMARY ist das Feld für den Titel des Kalenderereignisses.