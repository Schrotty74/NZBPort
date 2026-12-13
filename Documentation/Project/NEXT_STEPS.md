# Nächste Schritte – NZBPort

Stand: 13. Dezember 2026. Version 1.0, Build 15. Diese Liste ist keine automatische Beauftragung zusätzlicher Arbeit.

## Noch nicht gesondert bestätigte Bedienungsfälle

- Die Fensterreaktion bei automatischen NZBlnk-Übergaben im normalen Betrieb bestätigen. Ausblenden, Fehler und Wechsel zur manuellen Auswahl wurden automatisiert mit simulierten Antworten geprüft.

- Der Nutzer bestätigte Easynews einschließlich automatischer Übergabe sowie die Bedienung von „Suchdienst testen“. Die vollständige Weitersuche beim Ausfall eines Indexers ist für 1.0 mit simulierten Antworten geprüft. Live-Prüfungen einzelner Anbieter stehen unten. Die kompakteren Verbindungseinstellungen wurden bei Mindestbreite im Hintergrund gemessen. Der Nutzer bestätigte die kompaktere Suchdienstliste in der laufenden lokalen App.

- Die automatische Kategoriezuordnung mit eigenen SABnzbd-Kategorien im normalen Betrieb bestätigen. Der automatische Versand und die manuelle Auswahl wurden mit simulierten Antworten geprüft. Beim iPhone-Userscript 0.1.4 steht die Prüfung in Safari aus. Dazu gehören die Weitersuche nach einem fehlgeschlagenen Abruf und die Erkennung von `UHDBD`.

- Die Scrollkante in Version 1.0 unter macOS 27 bei passendem Anlass im Hintergrund prüfen. Kopf- und Fußleiste verwenden `safeAreaBar`. Die Darstellung mit „Ränder anzeigen“ ist separat zu bestätigen.
- Beim Import der Einstellungen ist noch offen, ob macOS das Anmeldeobjekt wie vorgesehen wiederherstellt. Der Nutzer hat Export, Zurücksetzen und Import bereits ausprobiert.
- Videothek hat die Mac-App und das iPhone-Userscript freigegeben. Eine erfolgreiche Live-Suche mit anschließendem NZB-Abruf steht noch aus. Dafür ist ein Konto mit API-Zugang nötig.

- Die Live-Suche bei NZBFinder mit einem Konto prüfen, das API-Zugriff hat. Der frühere Live-Test lieferte HTTP 401 und API-Fehler 102. Der simulierte Such- und Abrufweg war erfolgreich.

- Direkte Live-Suche und NZB-Abruf bei DrunkenSlug funktionierten mit einer 40-stelligen ID und einer Weiterleitung beim selben Anbieter. Unter iOS verursachte iCloud Privat-Relay beim Nutzertest eine Cloudflare-Sperre auch beim direkten API-Link in Safari. Nach Deaktivierung war der API-Link erreichbar; Suchanfragen wurden wieder gezählt, auch mit User-Agent und Domainfreigabe des Hauptskripts. Ein erfolgreicher NZB-Abruf im iOS-Skript steht noch aus. Keine experimentellen User-Agent- oder Domainänderungen übernehmen; bei erneuter Sperre Privat-Relay als mögliche Ursache prüfen. Details in PROJECT_CONTEXT.md.

- In der Mac-App „NZB-Datei speichern …“ mit dem nativen Speicherdialog prüfen und die gespeicherte Datei bei Bedarf manuell in SABnzbd öffnen. Automatisierte Tests decken Dateiabruf, unveränderte Passwortmetadaten, fehlende SABnzbd-Konfiguration, Abbrechen und Fehler ab.

- NinjaCentral im aktuellen iPhone-Skript mit gespeichertem API-Key prüfen. Ein früherer direkter API-Test lieferte einen passenden Treffer und eine gültige NZB-Datei.

- Liste wartender Eingänge, Kategorieanzeige und Kurzstatus im geöffneten Menü im normalen Betrieb prüfen.
- Die Zwei-Sekunden-Aktualisierung im normalen Betrieb bestätigen.
- Echte Abschluss-/Fehlermeldungen mit erteilter macOS-Benachrichtigungsfreigabe beobachten, einschließlich geschlossenem Fenster bei weiterlaufender Menüleisten-App. Keine zusätzlichen Downloads oder künstlichen Fehler allein dafür auslösen.
- Plattformkompatibilität auf macOS 26 und 27 getrennt bestätigen, bevor beide als praktisch getestet bezeichnet werden.

## Später prüfen: Easynews im iPhone-Userscript

Easynews als ein- und ausschaltbaren Suchdienst in die bestehende Reihenfolge aufnehmen. Für die Anmeldung sollen Benutzername und Passwort in den Script-Einstellungen hinterlegt werden. Suche und NZB-Abruf sollen direkt vom iPhone aus laufen. Bei einem Treffer übernimmt der bestehende Ablauf die Kategorieauswahl und die Übergabe an SABnzbd.

Zuerst auf dem iPhone mit Safari und der Userscripts-Erweiterung prüfen, ob Anmeldung, Suche und NZB-Abruf funktionieren. Für diesen Test keinen Auftrag an SABnzbd senden. Die Umsetzung ist für später vorgemerkt.

## Separates Projekt: NZBPort Downloader

Der eigenständige Usenet-Downloader mit Handy-Weboberfläche wird in [NZBPort Downloader](https://github.com/Schrotty74/NZBPort-Downloader) und im dazugehörigen Chat weitergeführt. NZBPort übergibt seine Aufträge weiterhin an SABnzbd.
