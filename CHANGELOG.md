# Changelog

## 1.2.5 Final · Build 125

- Migrationskonflikte werden als Warnungen der jeweiligen Symcon-Instanz protokolliert.

## 1.2.0 Final · Build 121

- Boost-Abbruch und Lüftungsstufe 1 werden separat bestätigt. Eine ausstehende Umschaltung wird erneut versucht.
- Auswahl der Sensorgruppen. Abgelehnte Sensorabonnements blockieren den Abruf nicht bis zum Zeitlimit.
- Die Migration protokolliert doppelte Variablen-Idents mit beiden Objekt-IDs.

## 1.1.1 · Build 120

- Statusvariablen liegen direkt unter der Instanz. Beim Update werden vorhandene Variablen unter Beibehaltung ihrer Objekt-IDs zurückverschoben. Leere Modulkategorien und die zugehörigen alten Variablenlinks werden entfernt.

## 1.1 Final · Build 119

- Konfigurierbare Überschriften für Standard- und Mini-Kachel. Die Steuerung startet eingeklappt.
- Einstellbare Boost-Laufzeit mit Countdown und Anforderung von Lüftungsstufe 1 bei Ablauf oder Abbruch.
- Originalvariablen in den Kategorien Messwerte, Steuerung und Diagnose. Die Migration behält ihre Objekt-IDs bei.
- Steuerbefehle aktualisieren nach RMI-Bestätigung die Bedienvariablen. Manuelle Aktionen haben Vorrang vor neuen Sensorabrufen.

## 1.0.5 · Build 118

- Leere eigene Überschrift erzeugt keinen Doppeltitel. Die Standard-Kachel hält Abstand zur Symcon-Titelzeile.

## 1.0.5 · Build 117

- Originalvariablen liegen direkt in Messwerte, Steuerung und Diagnose. Die Migration verschiebt die Variablen anhand ihrer bestehenden IDs und räumt die zugehörigen Links aus Build 116 auf.

## 1.0.5 · Build 116

- Steuerung in beiden Kacheln standardmäßig eingeklappt, Boost-Bedienung in der Mini-Kachel neu angeordnet.
- Aktionsvariable für die Boost-Laufzeit und separate Restzeitvariable. Unterkategorien mit Links auf bestehende Symcon-Variablen.

## 1.0.5 · Build 115

- Beide Kacheln zählen die Boost-Restzeit herunter. Beim Ablauf oder manuellen Ausschalten fordert Symcon Lüftungsstufe 1 an.

## 1.0.5 · Build 114

- Boost-Laufzeit in Minuten direkt in Standard- und Mini-Kachel einstellen und Boost starten oder abbrechen.

## 1.0.5 · Build 113

- Standard- und Mini-Kachel unterstützen Symcon-Titel, eine eigene Überschrift oder eine ausgeblendete Überschrift.

## 1.0.5 · Build 112

- Die Instanzmaske nennt den Modulautor in der letzten Zeile unter der Aktionsleiste.

## 1.0.5 · Build 111

- Nach RMI-Bestätigung aktualisieren Instanzbuttons, Variablenaktionen, Kacheln und Skriptaufrufe dieselben Bedienvariablen sofort.

## 1.0.5 · Build 110

- GitHub-Dokumentation steht in der Aktionsleiste direkt neben Zustand lesen.

## 1.0.5 · Build 109

- Manuelle LAN-C-Aktionen warten bis zu 30 Sekunden auf die Verbindung und erhalten Vorrang vor neuen Timerabfragen.
- Die Instanzmaske zeigt Fehler als verständliche Meldung. RMI-Bestätigungen ohne Nutzdaten enthalten kein leeres Antwortfeld.

## 1.0.5 · Build 108

- GitHub-Dokumentation als eigener Button rechts in der unteren Aktionsleiste.

## 1.0.5 · Build 107

- Sensor-Timer und manuelle Sensorabfrage nutzen getrennte Symcon-Einstiege ohne zusätzliche Skriptparameter.
- Einheitlicher Modulname Zehnder ComfoAir in Symcon, Visualisierung und Dokumentation.

## 1.0.5 · Build 106

- Symcon-Instanzmaske mit sichtbarem GitHub-Dokumentationslink, gegliederten Einstellungen, eigener Direktsteuerung und einer gemeinsamen Diagnoseleiste am Ende.

## 1.0.5 · Build 105

- Standard- und Mini-Kachel markieren fehlende, teilweise verfügbare und bei laufendem Polling veraltete Messwerte. Letzte Werte und bestehende Variablen-Idents bleiben erhalten.
- Sensorabfrage, Verbindungstest, Statusrücklesung und Steuerbefehle teilen sich eine Sperre pro Instanz. Die Diagnose erfasst die Dauer jedes Sensorabrufs.
- Unvollständige TCP-Telegramme beenden den Abruf mit Diagnose. Ein gültiger bestätigter Nullwert bleibt darstellbar.
- LAN-Suche und Updatepfad von 1.0.4 dokumentiert, Repository-Links aktualisiert und statische CI-Prüfungen wieder aufgenommen.

## 1.0.4

- LAN-Suche verwendet einen UDP-Socket mit expliziter Broadcast-Freigabe.
- Die Suche zeigt bei Erfolg die IP-Adresse des antwortenden Gateways an.

## 1.0.3 – Neuinstallation

- Separate Bibliotheks- und Modul-GUIDs sowie Funktionspräfix ZQN für die Neuinstallation.

- Mini-Kachel beginnt unterhalb der Symcon-Titelzeile und nutzt den Instanztitel der Visualisierung.

## 1.0.2 – 2026-11-09

- Wählbare Mini-Kachel mit drei Temperaturen auf einen Blick sowie ausklappbaren Messwerten und Steueroptionen.
- Beide Ansichten unterstützen Hell und Dunkel.
- Bibliotheks- und Modul-GUIDs aus 1.0.1 übernommen.

## 1.0.1 – 2026-11-07

- Einheitliches Grid-/Flex-Layout ersetzt die gestapelten Beta-CSS-Regeln.
- Kleine Kacheln ohne horizontale Überläufe; Hell-/Dunkelmodus erhalten.
- Lesebuttons werden nach Aufrufen wieder freigegeben.
- Automatische Browserprüfung und GitHub Actions ergänzt.
- Modul-IDs und PHP-Code unverändert; Paketversion 1.0.1, Build 101.

## 1.0.0 – 2026-10-30
- Release-Struktur und Metadaten für GitHub aktualisiert
- URL-Felder für Symcon ergänzt
- Eindeutige Variablenprofil-Bezeichnungen eingerichtet
- Korrektur des vorzeichenlosen Temperaturprofil-Timerwertes
- Dokumentation, Release-Checkliste und CI-Prüfungen ergänzt
- Sensorabfrage und Kachelvisualisierung aus der zuletzt erstellten Beta 1.9 übernommen

**Offen:** Tests mit weiteren Geräten der Q-Serie, Steuerbefehle und Langzeit-/Lasttests.
