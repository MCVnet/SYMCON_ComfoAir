# Zehnder ComfoAir – Version 1.0.5

Ein IP-Symcon-Modul (SymBox/Windows/Linux) zur lokalen Kommunikation mit **Zehnder ComfoAir** über die **ComfoConnect LAN C**. Keine Cloud, kein Docker, kein separater Python-Dienst.

> **Freigabestatus:** GitHub-Release-Kandidat 1.0.5. Die Sensordaten wurden auf einer ComfoAir-Anlage im Projekt erfolgreich ausgelesen. Steuerbefehle und die Kompatibilität mit weiteren Geräten der Q-Serie sind noch nicht vollständig mit echter Hardware validiert. Der Release ist **kein nachgewiesen produktionsreifer Stable-Release**.

## Voraussetzungen

- IP-Symcon **7.1 oder neuer** (HTML-SDK für Kachel)
- Zehnder ComfoAir der Q-Serie mit ComfoConnect LAN C im lokalen Netzwerk
- Netzwerkzugriff auf das Gateway (TCP/UDP Port **56747**)
- Ein öffentliches GitHub-Repository für die Installation per Modulverwaltung

## Installation in Symcon

1. In **Kerninstanzen → Modules/Modulverwaltung** die Repository-URL `https://github.com/MCVnet/SYMCON_ComfoAir` hinzufügen beziehungsweise das vorhandene Modul aktualisieren.
2. Unter **Instanz hinzufügen → Zehnder** `Zehnder ComfoAir` auswählen.
3. Gateway-IP eintragen und **Übernehmen** wählen. Ist die IP unbekannt, zuerst die LAN-Suche mit leerem Host starten und die angezeigte IP übernehmen. Standardport **56747** beibehalten, Gateway-Suche bei Bedarf wiederholen und danach Registrierung/Verbindung testen.
4. Das Abfrageintervall konfigurieren (0 = aus; positiver Wert mind. 5 Sekunden). Das Intervall ist eine Timer-Auslösezeit, keine garantierte Messwertfrequenz: der zeitlich begrenzte TCP-Abruf kann länger dauern.
5. Kachel im Visualisierungs-Editor platzieren, unter `Kachel-Design` Hell oder Dunkel und unter `Kachelansicht` Standard oder Mini wählen.
6. **Steuerbefehle freigeben** erst nach erfolgreicher Sensor- und Rückmeldungsprüfung aktivieren.

## Instanzmaske

Der Button **GitHub-Dokumentation ↗** steht direkt rechts neben **Zustand lesen** in der unteren Aktionsleiste. Die Einstellungen sind nach ComfoConnect LAN C, Sensorabfrage, Visualisierung und Steuerung gruppiert. Die Direktsteuerung ist aufklappbar und ordnet ihre Buttons nach Funktion. Gateway-Suche, Verbindungstest, Sensorabfrage und Statusrücklesung stehen ganz unten in einer Zeile.

Nach bestätigten Steuerbefehlen wird die zugehörige Bedienvariable aktualisiert, auch bei Bedienung über die Instanzmaske. Die Geräte-Rücklesung erfolgt separat über **Zustand lesen**.

Unter **Visualisierung → Kachelüberschrift** kannst du den Symcon-Titel verwenden, einen eigenen Text anzeigen oder die Überschrift ausblenden. Bleibt das Feld für die eigene Überschrift leer, gilt der Symcon-Titel. Ab Symcon 9.1 blendet das Modul die Titelzeile der Instanz bei einem eigenen Text oder im Modus **Überschrift ausblenden** aus. In älteren Versionen bleibt die Symcon-Titelzeile sichtbar.

In der Kachel unter **Steuerung → Boost** stellst du die Laufzeit in Minuten ein und wählst **Starten**. Der LAN C beendet den Boost nach Ablauf des Timers. Beide Kacheln zeigen die verbleibende Zeit für über das Modul gestartete Boosts. **Aus** bricht den Boost vorzeitig ab. Bei manuellem Abbruch oder Ablauf fordert Symcon Lüftungsstufe 1 an. Bei einem Verbindungsfehler beim Ablauf versucht Symcon die Umschaltung erneut, solange die Steuerung freigegeben ist. Die Instanzeinstellung **Boost-Dauer** liefert den Vorgabewert und gilt weiterhin für die Instanzbuttons und die Symcon-Variable.

Die Kachelsteuerung startet eingeklappt. Unter der Instanz stehen die Kategorien **Messwerte**, **Steuerung** und **Diagnose** mit den Originalvariablen. Beim Update bleiben ihre Objekt-IDs erhalten. Eigene Skripte, die eine Variable bisher per Ident direkt unter der Instanz gesucht haben, können stattdessen `ZQN_GetVariableID($instanzID, 'BoostDuration')` verwenden. Über die Aktion der Variable **Boost-Laufzeit starten** (`BoostDuration`) startet ein Wert von 60 bis 86400 Sekunden den Boost, `0` beendet ihn. **Boost-Restzeit** (`BoostRemaining`) zeigt die verbleibenden Sekunden.

## Funktionen

- Temperaturen Außen-/Zu-/Ab-/Fortluft
- Zu-/Abluftvolumenstrom, Leistungsaufnahme, Filter-Restlaufzeit
- Automatische zyklische Sensorabfrage mit Diagnosedaten
- Lüftungsstufen 0–3, Automatik/Manuell, Boost, Bypass, Temperaturprofil (Steuerung: hardwareseitig noch zu verifizieren)
- HTML-Kachel in hellem und dunklem Design

**Wichtig:** Bedienvariablen zeigen zuletzt *angeforderte*, nicht garantiert bestätigte Istzustände. Bei Problemen Steuerbefehle deaktivieren und Anlage am Originalbediengerät bedienen.

## Neuinstallation und bestehende Instanzen

Beim Update von 1.0.4 bleiben Bibliotheks- und Modul-GUIDs, Variablen-Idents und Verknüpfungen erhalten. Nur beim Wechsel von einer älteren Ausgabe mit anderen GUIDs müssen Einstellungen und Verknüpfungen übertragen werden.

Die Kacheln zeigen fehlende Messwerte als `—`. Die Sensorvariablen behalten ihre letzten Werte. Für IPSView und Automationen zeigen `Empfangene Sensoren` (Liste der PDIDs aus dem letzten erfolgreichen oder teilweisen Abruf) und `Letzte Sensorabfrage` (Zeitpunkt des letzten Abrufs mit mindestens einem gültigen Wert), welche Werte verfügbar und wie alt sie sind. Bei einem fehlgeschlagenen Abruf meldet `Empfangene Sensoren` den Fehlerzustand.

## Veröffentlichung

Der GitHub-Release und die Freigabe im Symcon Module Store sind getrennte Schritte. Siehe `docs/RELEASE_CHECKLIST.md` und `docs/STORE.md`.

## Rechtliches

Inoffizielles Community-Projekt, keine Zugehörigkeit zu oder Freigabe durch Zehnder. Das eingebettete Anlagenmotiv ist ein generiertes Visualisierungsbild und kein offizielles Produktfoto. **Die Lizenzfreigabe ist vor einer öffentlichen Open-Source-Veröffentlichung durch den Rechteinhaber zu klären.** Siehe `docs/LICENSING.md`.

## Responsive Kachelvisualisierung

Die überarbeitete HTML-Kachel passt Messwerte und Steuerung an kleine Kacheln,
Smartphones, Tablets und Desktop an. Details zu Breakpoints, Austausch und Tests:
[Responsive Kachel](docs/RESPONSIVE_TILE.md).

Die **Mini-Kachel** ist bis zu 272 px breit. Außenluft, Zuluft und Abluft bleiben
sichtbar. Die übrigen Messwerte und alle Steueroptionen liegen unter
**Details & Steuerung**.
