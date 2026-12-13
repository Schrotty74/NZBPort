# Chat-Startvorlage – NZBPort

Ich arbeite an NZBPort: https://github.com/Schrotty74/NZBPort

Verwende den aktuellen Repository-Root; keinen festen lokalen Benutzerpfad voraussetzen. Lies zuerst vollständig die globale `~/.codex/AGENTS.md`, dann die Root-`AGENTS.md` und danach:

1. `Documentation/Project/AGENTS.md`
2. `Documentation/Project/PROJECT_CONTEXT.md`
3. `Documentation/Project/NEXT_STEPS.md`

Prüfe den tatsächlichen Branch und Quellstand. Öffne danach nur die auftragsrelevanten Dateien. Version 1.0, Build 15, prüft Indexer-Treffer vor der SABnzbd-Übergabe, erkennt `UHDBD` und übergibt automatisch zugeordnete NZBlnk-Links im Hintergrund. Das separate iPhone-Userscript steht auf 0.1.4 und liegt unter `Userscripts/NZBPort.user.js`. Der eigenständige [NZBPort Downloader](https://github.com/Schrotty74/NZBPort-Downloader) wird in einem eigenen Repository und Chat weitergeführt. Keine getrennten Dev-/Beta-/Final-Branches voraussetzen und keinen Branch ohne Auftrag wechseln.

NZBPort ist eine native SwiftUI-/AppKit-Menüleisten-App für Apple Silicon ab macOS 26. Sie übergibt NZBlnk-Links und NZB-Dateien an SABnzbd. Nach NZBIndex, NZBKing und BinSearch folgen Treasure Maps, NewzBay, NinjaCentral, DrunkenSlug, NZBFinder und Videothek, wenn ihre jeweiligen API-Keys eingerichtet sind. Easynews folgt standardmäßig am Ende und nutzt Benutzername und Passwort. Easynews wurde mit einem echten Konto in der laufenden App geprüft. Die Suchdienste lassen sich einzeln testen. Kategorien haben einen eigenen Bereich; neue Kategorien lassen sich dort ausdrücklich in SABnzbd anlegen und vorhandene nach Bestätigung löschen. Die Standardkategorie ist geschützt. Ausblendungen und Favoriten bleiben lokal. Zwischen Statusabfragen liegen zwei Sekunden Wartezeit.

Unter „Kategorien …“ gibt es die automatische Zuordnung für Serien, Spiele, Filme und sonstige Titel. Eigene Titelregeln haben Vorrang. Ist der automatische Versand aktiviert, geht ein Auftrag mit passender, verfügbarer Kategorie direkt an SABnzbd. Sonst öffnet sich die Kategorieauswahl.

Keinen Schlüsselbund einführen, keine privaten Daten dokumentieren und keine festen lokalen Pfade einbauen. Die bestehende lokale Bundle-ID und damit vorhandene Einstellungen erhalten; öffentliche Pakete verwenden die öffentliche Kennung. Keine vorhandenen Prüfungen oder Bedienungsbestätigungen als neue Tests ausgeben.

Prüfungen bündeln und nur bei konkretem Anlass wiederholen. Nach Builds die vier Projektdateien prüfen und relevante Änderungen nachführen. Keine zusätzlichen Prüf-Apps oder Projektkopien ohne ausdrücklichen Auftrag.

Ohne ausdrücklichen Auftrag keine Commits, Pushes, Tags oder Releases. Neue Test- und Finalversion erstellen umfasst auch die Veröffentlichung; lokale Dev-Builds bleiben lokal. Nach App-Änderungen den Link zur gebauten App liefern. Selbst geöffnete Apps und Computersteuerung nach Abschluss beenden.

Für 1.0 bestanden 164 automatisierte Swift-Tests. Die Signatur der App in DMG und ZIP sowie die Paketprüfsummen wurden geprüft. App und Browser im Hintergrund bedienen. Die MacSoftware-Kopie liegt unter `Download/NZBPort/NZBPort.app`. Im selben Ordner liegt das iPhone-Userscript. Auf GitHub ist es als eigene Datei am Release verlinkt. Die Handbücher für Deutsch und Englisch liegen unter `docs/`.

Videothek hat die festen Präfixe für die Mac-App und das iOS-Skript freigegeben. Die Kennungen stehen in NewznabClient.userAgent und in Userscripts/NZBPort.user.js. Keine Keys dokumentieren.

Aktueller Auftrag:

<Aktueller Auftrag>
