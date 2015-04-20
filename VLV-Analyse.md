## Einstiegspunkt fürs parsen:
```HTML
<div id="rechtespalte2" class="stupla_veran">
<p class="stupla_cent1">Liste der Veranstaltungen</p>
```

## Aufbau der einzelnen Veranstaltungen:
```HTML
<div id=“NummerXY“> //ID-Nummer normal vorhanden
<p class="stupla_bold">Einführung in das Recht <a href="http://wcms3.rz.tu-ilmenau.de/%7Egoettlich/elvvi/sommer/list/fachseite.php?fid=C60784B844D7D273714D7283A4E159ED" target="_blank" title="Beschreibung von Einführung in das Recht (neues Fenster)">Beschreibung</a></p>
<p>Lesende(r): Prof. Weyand, Fak. WM</p>
<table border="1" cellspacing="0" summary="Liste der Veranstaltungen" width="99%">
<thead><tr>
<th class="stupla_fs09" scope="col">&nbsp;</th>
<th class="stupla_fs09" scope="col" axis="Tag">Wochentag</th>
<th class="stupla_fs09" scope="col" axis="Zeitraum/Datum">Zeitraum/ Datum</th>
<th class="stupla_fs09" scope="col" axis="Uhrzeit">Uhrzeit</th>
<th class="stupla_fs09" scope="col" axis="Raum">Raum</th>
<th class="stupla_fs09" scope="col" axis="Zielgruppe">Zielgruppe</th>
<th class="stupla_fs09" scope="col" axis="Änderungsdatum">Änderungsdatum</th>
</tr></thead>
<tbody><tr valign="top">
<th class="stupla_fs09" axis="Vorlesungen:" scope="rowgroup" width="10%">Vorlesungen:</th>
<td width="10%">Dienstag</td>
<td width="10%">15.- 28. KW</td>
<td width="10%">09.00 - 10.30</td>
<td width="20%">Audimax</td>
<td width="20%">WI 4.FS 1, WI 4.FS 2</td>
<td width="20%">Geändert am: 27.11.14</td>
</tr>
</tbody> <tbody><tr valign="top">
<th class="stupla_fs09" axis="Übungen:" scope="rowgroup" width="10%">Übungen:</th>
<td width="10%">Mittwoch</td>
<td width="10%">21., 22., 24.- 27. KW</td>
<td width="10%">16.45 - 18.45</td>
<td width="20%">Sr Oe 305</td>
<td width="20%">WI 4.FS 1, WI 4.FS 2</td>
<td width="20%">Geändert am: 26.02.15</td>
</tr>
</tbody></table>
</div>
```

## Aufbau einer Veranstaltung:
1.	Nummern-ID der Veranstaltung
   a.	Name der Veranstaltung inklusive Referenzlink
   b.	Name des Professors
   c.	`<thread>` Prüfkopf
   d.	`<tbody>` Vorlesungsdaten oder Übung // Struktur beider Veranstaltungen gleich
      i.	Wochentag
      ii.	Kalenderwoche
      iii.	Ort
      iv.	Seminargruppen
