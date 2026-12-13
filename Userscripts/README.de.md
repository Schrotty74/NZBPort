# NZBPort-Userscript fürs iPhone

[English](README.md)

Lade [NZBPort.user.js 0.1.4](https://github.com/Schrotty74/NZBPort/releases/download/v1.0/NZBPort.user.js) aus dem Release NZBPort 1.0 herunter und installiere es in Safari mit der Userscripts-Erweiterung. Das Skript läuft unabhängig von der Mac-App. Eine JSON-Sicherung aus dem vorherigen Skript kannst du in den Skript-Einstellungen unter **Import / Export** öffnen und anschließend speichern.

## Funktionen

- Tippe auf einen NZBlnk, um nach dem passenden Release zu suchen. Ist die Kategorieauswahl eingestellt, öffnet sich nach einem Treffer das Menü. Sobald du eine Kategorie auswählst, sendet das Skript die NZB an SABnzbd.
- Wähle auf NewzBay **Download → An SABnzbd senden**. Das Skript nutzt deine NewzBay-Anmeldung in Safari. Bei aktivierter Erkennung sendet es direkt, wenn eine passende SABnzbd-Kategorie verfügbar ist. Sonst öffnet es das Kategorienmenü.
- Im Bereich **Indexer** kannst du die Suchreihenfolge ändern und Dienste einzeln deaktivieren. Im Bereich **SABnzbd** legst du eigene Titelregeln und Zielkategorien fest. Das eigenständige Wort „Complete“ zählt als Serienmerkmal. `UHDBD` zählt als Filmmerkmal.
- Das Skript prüft den NZB-Abruf und versucht bei Fehlern den nächsten aktiven Indexer. Mit **NZB-Datei speichern** legst du die geprüfte Datei lokal ab.
- In den Einstellungen kannst du API-Keys für Treasure Maps, NewzBay, NinjaCentral, DrunkenSlug, NZBFinder und Videothek hinterlegen. Videothek setzt API-Zugang und die Freigabe des Tools voraus. Die exportierte Einstellungsdatei enthält deine API-Keys. Bewahre sie privat auf.
