# Meine Ziele

App zum Eintragen und Abhaken eigener Ziele für fünf Zeiträume: Woche, Monat, 1 Jahr, 5 Jahre, 10 Jahre.

- Ziele hinzufügen, abhaken, bearbeiten (Notiz, Zeitraum, Datum) und löschen, mit „Rückgängig“
- Das Zieldatum wird aus dem Zeitraum berechnet und lässt sich ändern
- Nicht geschaffte Ziele bleiben sichtbar und können neu angesetzt werden
- Installierbar und offline nutzbar (PWA)

## Starten

Kein Build nötig:

    python3 -m http.server 8000

Dann http://localhost:8000 öffnen. Zum Installieren auf dem Handy muss die App über HTTPS laufen, z. B. mit GitHub Pages.

## Speicherung

Eigenständig gehostet liegen die Ziele im `localStorage` des Browsers, also nur auf diesem Gerät.
Als Claude-Artifact liegen sie im privaten Bereich der Artifact-Datenbank und sind auf allen Geräten mit demselben Konto verfügbar.
