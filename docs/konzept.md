# Konzept: Randale Zentrale

Stand: 19.12.2026, erster Entwurf

## 1. Problem

- Keine Übersicht über GitHub-Issues, Pull Requests und laufende KI-Entwicklungen
- Wissen, Anleitungen, Screenshots und Absprachen gehen in Discord verloren
- Aufgaben und offene Entscheidungen werden vergessen
- Unklar, wer gerade woran arbeitet; Konflikte durch parallele Entwicklung mit mehreren KIs
- Spontane Ideen werden nicht festgehalten, keine gemeinsame Roadmap
- Hoher Koordinationsaufwand bei einer Person
- Begrenzte KI-Kontingente müssen sinnvoll verteilt werden

## 2. Idee

Eine eigene Webseite als Oberfläche, Nextcloud als Datenhaltung im Hintergrund.

```
Browser  ->  Randale Zentrale (Webseite + PHP-Backend)  ->  Nextcloud
                                                     \->  GitHub (später)
                                                     \->  Discord-Bot (später)
```

Das Backend läuft auf dem eigenen Server. Es hält die Zugangsdaten und übersetzt zwischen
unserer Oberfläche und den Nextcloud-Schnittstellen.

## 3. Basis: Werkbank-Kern aus dem Aufgabenplaner

Wir fangen nicht bei null an und kopieren auch nicht den ganzen Aufgabenplaner
(Repo `Schwatten1987/to-do-manager`). Die Werkbank-Teile werden herausgelöst und im
neuen Repo sauber in Module aufgeteilt. Beide Apps entwickeln sich danach getrennt weiter.
Bewährt sich der Kern, kann Makeit Easy ihn später ebenfalls nutzen.

- **Übernehmen:** Themen, Schritte, Checkpunkte, Verantwortung und das KI-Austauschformat
  (`werkbank-thema`), dazu Ideen sowie Login und Sync aus dem PHP-Backend.
  Die Funktionsweise der Werkbank bleibt im Kern gleich.
- **Weglassen:** Einkauf, Rezepte, Essen, Haushalt und alles, was das Team nicht braucht.
- **Neu:** Oberfläche fürs Team, mehrere Benutzer pro Thema. Dateien und Wissen liegen in Nextcloud.

Vorerst nur Konzept. Es wird noch kein Code kopiert. Vorher klären wir, welche Teile des
bestehenden Backends sich sauber herauslösen lassen und wie Nextcloud-Login und
Werkbank-Sync zusammenspielen.

## 4. Zuordnung der Nextcloud-Bausteine

| Bedarf | Nextcloud-Baustein | Schnittstelle |
|---|---|---|
| Anmeldung, Benutzer, Rechte | Nextcloud-Konten und Gruppen | Login Flow v2 oder OAuth2 |
| Wer macht was, Roadmap | Deck (Boards, Karten, Zuweisung) | Deck-REST-API |
| Dateien, Bilder, Screenshots | Dateiablage | WebDAV |
| Anleitungen, Entscheidungen, Vorgaben | Collectives (Wiki) | REST/WebDAV (zu prüfen) |
| KI-Zugriff | Nextcloud-MCP-Connector | MCP, über das KI-Abo |

Offen: Welche Nextcloud-Version und welche Apps (Deck, Collectives) sind installiert?

## 5. Version 1 (klein halten)

1. Anmeldung mit dem Nextcloud-Konto
2. Board "Wer macht was" auf Basis von Deck: Karten, Zuständige, Status
3. Dateibereich: Bilder und Dateien hochladen, ansehen, einer Karte zuordnen

Nicht in Version 1: Wiki, GitHub, Discord-Bot, Ideenabstimmung, KI-Zusammenfassungen.

## 6. Danach (Reihenfolge offen)

- Persönliche Ansicht: nur meine Aufgaben, filterbar nach Status und Priorität
- Abhängigkeiten und blockierte Aufgaben
- Offene Entscheidungen mit Zuständigkeit
- Ideenpool mit Abstimmung, Übernahme in die Roadmap
- Wissensbereich (Collectives), verknüpft mit Aufgaben
- GitHub: Issues, Pull Requests und Branches an Karten hängen, Überschneidungen melden
- Discord-Bot: gezielt Nachrichten und Anhänge als Wissen, Idee oder Aufgabe übernehmen; persönliche Benachrichtigungen
- KI per Nextcloud-MCP: zusammenfassen und aufbereiten

## 7. Technik und Sicherheit

- Frontend: schlanke Webseite, eigenes Design
- Backend: PHP, Sitzungen serverseitig, App-Passwörter oder OAuth-Token nur auf dem Server
- Der Browser ruft nur das eigene Backend auf (kein direkter Nextcloud-Zugriff, kein CORS-Thema)
- Rechte richten sich nach den Nextcloud-Rechten des angemeldeten Kontos
- Keine feste Projektleiterrolle: alle im Team sind gleichberechtigt

## 8. Offene Fragen

- Läuft Deck bereits, und ist Collectives installiert?
- Eigene Subdomain für die Seite? Wo wird gehostet?
- Anmeldung: Login Flow v2 oder OAuth2? (klären nach Blick auf die Nextcloud-Version)
- Welche Teile des Aufgabenplaners lassen sich sauber herauslösen (Backend, Datenmodell, Sync)?
- Soll Makeit Easy später dieselbe Anbindung nutzen?
- Erste Testgruppe: Schwatten, Mücke und wer noch?

## 9. Nächste Schritte

1. Nextcloud-Version und installierte Apps prüfen
2. Konten für Mücke und die anderen anlegen
3. Deck-Board "Randale" anlegen und Aufgaben aus der Werkbank übernehmen
4. Kleinen Prototyp: Login plus Board lesen
