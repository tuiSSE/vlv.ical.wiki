## Chrome
#### Struktur
```bash
.
|-- script.js
|-- manifest.json
`-- popup.html
```
- `manifest.json` enthält die Beschreibung des Plugins
  - Wie heißt es? Wann/Wo wird es ausgeführt? Wo liegen entsprechende Dateien?
- `popup.html` wurde in dem Manifest als zu rendernde Datei angegeben, wenn das Plugin angeklickt wird
  - es ist quasi eine eigene Website in dem Popup Fenster des Plugins in dem dann Einstellungen vorgenommen werden können
- `script.js` wurde in dem Manifest als zu rendernde Datei angegeben, wenn die URL `http://www.tu-ilmenau.de/vlv/*`entspricht

#### manifest.json
```json
{
  "name": "VLV.ical",
  "description": "export events from VLV as *.ics",
  "version": "0.0",
  "manifest_version": 2,
  "browser_action": {
      "default_title": "VLV.ical",
      "default_popup": "popup.html" },
  "content_scripts": [{
    "matches": ["http://www.tu-ilmenau.de/vlv/*"],
    "js": ["script.js"] }]
}
```

#### script.js
- `script.js` wurde im Manifest als zu rendernde Datei angegeben, wenn die Seite `http://www.tu-ilmenau.de/vlv/*` aufgerufen wird
- bei jedem Seitenaufruf, wenn die URL mit obigen Muster übereinstimmt, wird dieses Javascript ausgeführt

#### popup.html
- `popup.html` wurde im Manifest als zu rendernde Datei angegeben, wenn das Pluginfenster geöffnet wird
- der Inhalt dieses Popups ist eine eigene HTML Seite und somit frei gestaltbar