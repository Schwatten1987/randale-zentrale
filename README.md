# Randale Zentrale

Team-Tool für die gemeinsame Planung und Entwicklung des Browsergames **Randale**.

Eine eigene Webseite mit kleinem PHP-Backend, die im Hintergrund **Nextcloud** ansteuert.
Nextcloud liefert Konten, Rechte, Dateien, Aufgaben-Boards und Wiki. Die Seite liefert
Aussehen und Bedienung, zugeschnitten auf unser Team.

## Warum?

Die Zusammenarbeit läuft heute über Discord, Bildschirmfreigaben und GitHub. Dabei gehen Wissen,
Absprachen und Ideen verloren, und niemand hat den Überblick, wer woran arbeitet.
Details: [docs/konzept.md](docs/konzept.md).

## Stand

Konzeptphase. Noch kein Code.

## Grundsätze

- Nextcloud ist führend für Konten, Dateien, Aufgaben und Wissen. Wir bauen nichts doppelt.
- Der Browser spricht nie direkt mit Nextcloud, nur mit unserem Backend.
- Zugangsdaten liegen nur auf dem Server.
- Version 1 bleibt klein.
