# Release-Checkliste 1.2.5

- [x] `library.json`/`module.json` gültiges JSON, URL-Werte als Strings
- [x] Separate Bibliotheks- und Modul-GUIDs geprüft
- [x] Modulname entspricht PHP-Klassenname (ohne Leerzeichen)
- [ ] PHP-Syntaxprüfung im CI-Lauf bestätigen
- [x] Kachel mit `GetVisualizationTile`, `SetVisualizationType`, `requestAction` überprüft (statisch)
- [x] Keine Live-Verbindung/Client Socket im Polling-Modul
- [x] GitHub Actions für statische PHP-, JSON- und JavaScript-Prüfungen vorhanden
- [ ] Instanz-Neuanlage auf frischer SymBox prüfen
- [ ] Upgrade einer bestehenden SymBox-Instanz von 1.0.4 prüfen
- [ ] Sensor-Aktualisierung über längere Zeit bei 5/30/60 Sekunden prüfen
- [ ] Schreibbefehle inkl. realer Zustandsrückmeldung am Gerät prüfen
- [ ] Weitere Geräte der Q-Serie an echter Hardware prüfen
- [ ] Lizenz- und Bildnutzungsrechte verbindlich klären
- [ ] Abschlussprüfung im Symcon Module Store durchführen

Für den Symcon Module Store stehen die oben aufgeführten Hardware-, Lizenz- und Freigabeprüfungen noch aus.
