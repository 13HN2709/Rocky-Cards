# Rocky Cards – Projektkonzept

Stand: 31.12.2026 · Nur Dokumentation · Umsetzung zurückgestellt bis Rocky Survival abgeschlossen und der nächste Arbeitsauftrag erteilt ist.

## Ziel und Prioritäten

Eine übersichtliche Android-Sammlung klassischer Kartenspiele, die Spaß am Spielen statt an Kaufmechaniken hat. Kernanwendungsfall: vier Plätze am digitalen Kartentisch, zwei Menschen auf getrennten Android-Geräten und zwei Bots. Das soll sowohl im gleichen WLAN als auch über getrennte Internetverbindungen funktionieren. Keine öffentlichen Zufallslobbys für die erste Fassung erforderlich.

- Kostenloses Spielen ohne Werbung, Abo, In-App-Käufe, Energie-, Münz- oder Wartesystem; keine Echtgeld-Einsätze.
- Deutsch zuerst, große lesbare Schrift, große Trefferflächen, eigener Stil und eigene Grafiken.
- Singleplayer ohne Internet nutzbar; kein Online-Konto für Offline-Spiele.
- Private, eingeladene Mitspieler statt öffentlicher Räume als Standard.
- Gemeinsame Funktionen für Spiele, aber jeweils eigenständige Regelmodule.

## Startseite und Spielmodi

Startseite mit Spielkacheln und separaten Bereichen für Profil, Freunde, Statistiken und Einstellungen. Nach Spielauswahl nur die für das gewählte Spiel sinnvollen Optionen anbieten. Zurück aus einem Spiel mit Bestätigung bei laufender Partie; keine unbeabsichtigten Datenverluste.

| Spiel | Allein | Bots | Zwei Menschen | Gemischt | Priorität |
| --- | --- | --- | --- | --- | --- |
| Rocky Classic | Übung gegen Bots | Ja | Ja | Zwei Menschen + zwei Bots (vier Plätze) | 1 |
| Solitär (Klondike) | Ja | Nein | Nein | Nein | 2 |
| Mau-Mau | Gegen Bots | Geplant | Geplant | Geplant | 3 |
| Schwimmen (31) | Gegen Bots | Geplant | Geplant | Geplant | 4 |

Anzahl der Spielerplätze und konkrete Regelvarianten werden pro Spiel festgelegt. Weitere Klassiker später nach Bedarf. Solitär benötigt keinen Multiplayer-Modus. Für Rocky Classic: private Räume erstellen, Einladung an bestätigte Freunde senden, optional Raumcode, freie Plätze bewusst mit Bots füllen, Bereitschaft und Start, Ergebnis anzeigen, Revanche.

### Rocky Classic (erster Umfang)

Eigene Variante eines Farb- und Zahlen-Ablegespiels: Karten nach passender Farbe, Zahl oder Aktionssymbol ablegen; bei Bedarf ziehen; spezielle Karten für Richtungswechsel, Aussetzen, Ziehen und Farbwahl. Ziel: als erster keine Handkarten mehr haben. Eigener Warnruf bei letzter Karte (Bezeichnung noch offen). Detailregeln wie Anzahl Startkarten, Strafkarten, Stapeln, erlaubtes Ziehen, Zwei-Spieler-Sonderfälle und Punktewertung vor Umsetzung explizit festlegen. Kein Nachbau fremder Grafiken, Schriftzüge, Regeltexte oder Assets. Eigene Karte mit Rocky-Logo, Farb- und Symbolkennzeichnung, gut unterscheidbar auch bei Farbsehschwäche.

### Spieler und Bots

Private Freundesliste mit eindeutiger Spielerkennung, Namen und optionalem Avatar. Freundschaftsanfragen annehmen/ablehnen; Einladungen nur durch berechtigte Kontakte. Online-Status nur für bestätigte Kontakte, keine unnötigen persönlichen Daten. Ingame-Einladung als primärer Weg, Raumcode als Zusatz. Für dauerhafte Freunde muss die spätere Anmeldung eine beständige Identität unterstützen. Gastmodus, optionaler Login sowie Wiederherstellung und Löschung werden vor Implementierung gewählt.

Bots nutzen dieselben legalen Aktionen wie Menschen und nur regelgerecht bekannte Informationen, keine Kenntnis gegnerischer verdeckter Karten. Einstellbare Schwierigkeit (einfach/normal/schwierig) als Ziel; anfangs genügt eine robuste regelkonforme Strategie. Bei Abbruch Pause/Wiederverbindung oder ausdrücklich vereinbarter Bot-Ersatz, nicht ungefragt ein Ranglistenverlust.

## Vorgeschlagene technische Architektur (noch nicht implementiert)

- Android-App als APK über GitHub; modulare Oberfläche, Kartenrendering, gemeinsame Spielauswahl und Einstellungen.
- Regelkern unabhängig von Android-Oberfläche und Netzwerk: Kartenstapel, Spielerzüge, Aktionsvalidierung, Zugreihenfolge, Zufallsquelle, Sieg, Partieabschluss. Offline und Online teilen dieselben versionierten Regeln.
- Lokaler Spielcontroller für Offline-Modus; getrennte Netzwerk-Schnittstelle für Lobby, Einladungen und Partien. Erst eine vollständige Offline-Partie mit Bots, dann Online-Transport, nicht beide gleichzeitig ungeprüft entwickeln.
- Online zunächst ein vertrauensbasierter privater Spieltisch. Ein festgelegter Host verwaltet Stapel und Route der Züge; keine Klartext-Hände aller Spieler im gemeinsam lesbaren Raum. Teilnehmer erhalten nur eigenen Handzustand, öffentliche Karten und Handkartenzahlen. Raum, Zugnummer, Versionskennung und Aktion eindeutig prüfen; Transaktionen bei konkurrierenden Zügen, Duplikaterkennung, Wiederverbindung, eindeutige Zuständigkeit für Bots und Abschluss. Host-Ausfall muss sichtbar behandelt werden.
- Ein Host auf einem Endgerät ist keine manipulationssichere Serverinstanz. Falls später öffentliche kompetitive Spiele gewünscht sind, separat serverautorisierte Regeln und faires Mischen konzipieren; keinen Cheat-Schutz versprechen, den wir nicht nachweisen können.

### Kostenlose Online-Option (geplant)

Bevorzugt Firebase Realtime Database im **Spark-Tarif**: nach Prüfung am 31.12.2026 maximal 100 gleichzeitig verbundene Geräte, 1 GB Speicher, 10 GB/Monat Downloads. Für wenige private Kartentische voraussichtlich ausreichend. Keine Zahlungsdaten für diesen Ansatz hinterlegen, kein Wechsel auf Blaze, keine kostenpflichtigen Funktionen. Bei Erreichen der Freigrenzen verständliche Meldung und Offline-Spiel weiterhin anbieten; kein stilles Upgrade. Konditionen vor tatsächlicher Einrichtung erneut prüfen.

- Firebase Authentication mit passend ausgewählter kostenloser Anmeldemethode (keine SMS-Zwangsanmeldung); dauerhafte Profile und minimierte Daten.
- Datenbank mit standardmäßig verweigertem Zugriff, Regeln für Eigentümer, bestätigte Freundschaften und authentifizierte Raumteilnehmer; getrennte öffentliche/private Spielzustände. Testfälle auch für unberechtigte Lese- und Schreibzugriffe.
- Private Raumcodes nicht als alleinige Autorisierung verwenden, Einladungen mit Ablauf und Widerruf, keine öffentlichen Sammlungen privater Profile, keine persönlichen Informationen im öffentlichen Git-Repository.
- Nur HTTPS/TLS, kein Tracking oder werbebasierter SDK-Zusatz, keine geheimen Servicekontoschlüssel in App oder Repo. Online-Daten und Aufbewahrung minimieren, verständliche Datenschutzhinweise vor Veröffentlichung. Standort/Rechte unnötig.
- Verbindungsschwankungen und offene App im Vordergrund als erster Anwendungsfall; Hintergrund-Push-Einladungen nur später separat planen.
- Tailscale als alternative private Netzverbindung, jedoch zusätzliche App auf beiden Endgeräten. Supabase als Alternative falls sinnvoll, kostenlose Projekte können bei Inaktivität pausieren. Keine Konten oder Infrastruktur angelegt.

Quellen (Tarife und Technik, geprüft 31.12.2026):
- [Firebase Tarife](https://firebase.google.com/pricing)
- [Firebase Spark/Blaze](https://firebase.google.com/docs/projects/billing/firebase-pricing-plans)
- [Realtime Database Grenzen](https://firebase.google.com/docs/database/usage/limits)
- [Realtime Database Abrechnung](https://firebase.google.com/docs/database/usage/billing)
- [Firebase Sicherheitsregeln](https://firebase.google.com/docs/database/security/)
- [Tailscale Personal](https://tailscale.com/docs/account/manage-plans/free-plans-discounts)
- [Supabase Projektpausen](https://supabase.com/docs/guides/platform/free-project-pausing)

## Eigenständige Identität

Rocky Cards und Rocky Classic als Arbeitsnamen; vor öffentlicher Veröffentlichung die Namen auf mögliche Rechte Dritter prüfen. Keine fremden Logos/Marken in Titel, Icon, Shop-Keywords oder Karten; keine ähnlich klingenden Schreibweisen bewusst als Ersatz für andere Marken. Das Projekt verwendet eigene Karten, Grafiken, Text und Code. Eigene Regelvarianten, keine übernommenen Regelhefte. Für Assets Herkunft und Lizenzen dokumentieren; App-Lizenz separat entscheiden. [§ 14 MarkenG](https://www.gesetze-im-internet.de/markeng/__14.html), [§ 23 MarkenG](https://www.gesetze-im-internet.de/markeng/__23.html).
