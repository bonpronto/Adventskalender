# 🎄 Captain Pineapple Adventskalender

Ein Adventskalender als Webseite mit dem 24-teiligen Weihnachtsfilm **„Captain Pineapple“** von Herr Bergmann. Jeden Tag im Dezember öffnet sich ein Türchen, und die passende Folge aus der YouTube-Playlist läuft direkt im Kalender.

> **Inoffizieller Fan-Kalender.** Nicht von Herr Bergmann oder seinem Management. Die Videos werden nur über den offiziellen YouTube-Player eingebettet, es wird nichts kopiert oder gespeichert.

Playlist: <https://www.youtube.com/playlist?list=PL4DfrYdWSbL8MJuJfXuctmmq2_2RvdSPq>

## Starten (Windows)

1. Den kompletten Ordner auf den PC legen (alle Dateien zusammen lassen).
2. Doppelklick auf **`Kalender starten.bat`**.
3. Der Browser öffnet `http://localhost:8080`. Das Konsolenfenster offen lassen, zum Beenden schließen.

Benötigt wird nur Windows mit PowerShell, das ist schon vorhanden. Der Server ist nur von diesem PC aus erreichbar.

## So funktioniert's

- Der Kalender gilt für den **1. bis 24. Dezember 2026**.
- Es lässt sich **nur das Türchen des heutigen Tages** öffnen. Alle anderen sind gesperrt.
- Vor dem 1. Dezember zeigt der Kalender „Der Kalender startet am 1. Dezember“.
- Gesehene Türchen werden im Browser mit einem Haken markiert.
- Türchen *n* spielt Teil *n* der Playlist.

## Warum über localhost?

YouTube erlaubt das Einbetten nicht, wenn die `index.html` direkt per Doppelklick geöffnet wird (Fehler 153). Über `localhost` oder eine echte Webadresse läuft der Player. Öffnest du die Datei trotzdem direkt, zeigt das Türchen stattdessen den Button **„Auf YouTube ansehen“**, der zum richtigen Teil springt.

## Dateien

| Datei | Zweck |
| --- | --- |
| `index.html` | Der komplette Kalender (HTML, CSS, JS) |
| `app.json` | Name, Version und Changelog (einzige Quelle der Version) |
| `server.ps1` | Kleiner lokaler Webserver (PowerShell) |
| `Kalender starten.bat` | Startet den Server und öffnet den Browser |
| `README.md` | Diese Anleitung |

## Anpassen

Am Anfang des Skripts in `index.html`:

- `APP.year`: Jahr des Kalenders (aktuell `2026`). Für das nächste Jahr ändern.
- `APP.playlist`: ID der YouTube-Playlist.
- `ALLOW_PAST`: `true` = auch vergangene Türchen lassen sich nachholen.
- `TRY_EMBED`: `false` = Video nie einbetten, immer nur Link zu YouTube.

## Probleme

- **Fehler 153 oder „YouTube is not currently available on this device“:** Kalender über `Kalender starten.bat` öffnen, nicht per Doppelklick auf `index.html`. Hilft das nicht, den Button „Auf YouTube ansehen“ nutzen.
- **Port 8080 ist belegt:** In `Kalender starten.bat` die Zahl `8080` durch einen freien Port ersetzen, z. B. `8081`.
- **Alle Türchen gesperrt:** Vor dem 1. Dezember 2026 ist das normal.

## Version

Aktuelle Version steht in `app.json` und im Footer des Kalenders. Dort gibt es auch den Changelog.
