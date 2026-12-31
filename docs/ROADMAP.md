# Rocky Cards – Roadmap und Übergabe

Stand: 31.12.2026

**PAUSE:** Ausschließlich die Dokumentation ist beauftragt. Rocky Survival hat Vorrang. Kein Spielcode, keine GitHub-Action, kein APK-Build, keine Backend-Einrichtung. Erst nach erneuter ausdrücklicher Freigabe von Rocky Cards mit der Umsetzung beginnen.

## Paket 0 – Dokumentation

- [x] Projektidee und fairer kostenloser Spielansatz festgehalten.
- [x] Reihenfolge und sinnvolle Einzel-/Mehrspieleroptionen pro Spiel dokumentiert.
- [x] Kernfall: zwei Menschen und zwei Bots über Internet, Freundesliste und Ingame-Einladungen.
- [x] Kostenlose technische Optionen verglichen; Firebase Spark als bevorzugter Vorschlag mit festen Kostengrenzen dokumentiert.
- [x] Eigenständige Marke, Assets und Regeltexte als Vorgabe dokumentiert.
- [x] Entwicklungs- und Prüfreihenfolge beschrieben.

## Paket 1 – Offline-Grundlage (geplant, nicht begonnen)

- [ ] Android-Projektstruktur, Paketkennung, abgestimmte Mindestversion, Versions-/Lizenzkonzept.
- [ ] Startseite und modulare Spielauswahl: nur verfügbare Spiele aktiv.
- [ ] Eigene Karten, zugängliche Symbole, Spielfeld, Auswahlmenü und Ergebnisansicht.
- [ ] Rocky Classic: eigene Regeldefinition abschließen; pure Regel-Engine, Zug-/Aktionsvalidierung, Mischen, Spielende.
- [ ] Offline-Partie mit regelkonformen Bots, einstellbare Regeln, Rückkehr und Revanche.
- [ ] Unit-Prüfungen für alle Regelvarianten, Kartenbestand/Handgrößen, Zugfolge, Aktionskarten, letzte Karte, illegale Züge und deterministische Teststapel.
- [ ] Freigegebener CI-Build; echte Android-Geräteprüfung durch den Auftraggeber.

## Paket 2 – Private Online-Partien (geplant)

- [ ] Firebase-Spark-Konditionen erneut prüfen, Projekt nur nach Freigabe und ohne zahlungspflichtige Optionen einrichten.
- [ ] Authentifizierung, beständige Spielerprofile, Freundschaft, Online-Status, Anfragen, Ingame-Einladungen und optionaler Raumcode.
- [ ] Private Partie mit zwei Handys und zwei Bots, später weitere zulässige Platzkombinationen.
- [ ] Getrennter Transport und Spielzustand, Zugnummer, Versionskontrolle, Wiederverbindung und Revanche; verdeckte Karten geschützt.
- [ ] Negative Sicherheitstests für Fremdzugriff, ungültige Einladungen, doppelte/veraltete Züge, Verbindungsabbrüche und Host-Ausfall; faire Bot-Züge.
- [ ] Tatsächlicher Test über zwei unterschiedliche Internetverbindungen, erst nach bestätigter Freigabe.
- [ ] Geräteprüfung und transparente Datenschutzhinweise; keine Zahlungs- oder Werbeintegration.

## Paket 3 – Weitere Spiele (geplant)

- [ ] Solitär/Klondike als reines Einzelspiel.
- [ ] Mau-Mau, dann Schwimmen (31) mit eigenen Regelmodulen und passenden Spielmodi.
- [ ] Gemeinsame Statistiken (ohne spielbegrenzende Münzen, ohne Echtgeld).
- [ ] Weitere Klassiker erst nach Absprache, keine nicht gewünschten Funktionen.

## Übergabe

Repository: [13HN2709/Rocky-Cards](https://github.com/13HN2709/Rocky-Cards). Basis: Main-Commit `78a7d7b24cd0ad56f9c6f58f9c35b2236b8cdcf0`, ursprüngliche README Blob `fc1829a2e1790dedf8a41b16aa724fc565016086`. Änderungen in diesem Paket: README.md, docs/KONZEPT.md, docs/ROADMAP.md; ausschließlich Development. Main bleibt unverändert. Dieses Dokument enthält Planung und abgeschlossene Dokumentationsschritte, keine Aussage über erfolgreich gebaute oder getestete Software.

Vor der Fortsetzung Repository, Branch, Dateiinhalte und Blob-SHAs erneut prüfen. In zusammenhängenden Paketen arbeiten, jede Änderung dokumentieren, Stabilität priorisieren. Main nur nach ausdrücklicher Freigabe; keine eigenständigen Actions, Builds, Flash- oder Hardwaretests. Nächster Schritt nach Freigabe: Paket 1 mit finaler Regeldefinition, Spieloberfläche und lokalem Kern.
