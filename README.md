# Mode am Morgen

Eine kleine Web-App mit aktuellen Modenachrichten und Events, installierbar auf iPhone, Android und Mac.

## Funktionen
- Meldungen der letzten 7 Tage, zuerst 4, dann in Zehnerschritten („Mehr laden“ / „Schließen“)
- Ansicht als Buch oder Liste
- Designs: Monochrom, Zeitung, Laufsteg
- Favoriten mit Post-its zum Sortieren
- Menüsprache Deutsch oder Englisch

## So kommen die Nachrichten
Einmal täglich (04:00 UTC) liest `update.py` die RSS-Feeds der Modemedien und erzeugt `news.json`.
Titel und Anrisse bleiben in der Sprache der Quelle, meist Englisch. Ein API-Schlüssel ist nicht nötig.

## Einrichten
1. Öffentliches Repository `mode-am-morgen` anlegen.
2. Alle sichtbaren Dateien hochladen.
3. **Settings → Pages → Source:** „GitHub Actions“.
4. Die Datei `.github/workflows/news.yml` anlegen und den Inhalt aus `workflow-news.yml` einfügen.
5. Unter **Actions** warten, bis „Mode-News“ grün ist.

Adresse der App: `https://DEIN-BENUTZERNAME.github.io/mode-am-morgen/`

## Installieren
- **iPhone:** in Safari öffnen → Teilen → „Zum Home-Bildschirm“
- **Android:** in Chrome öffnen → Menü → „App installieren“
- **Mac:** in Safari öffnen → Ablage → „Zum Dock hinzufügen“ (ab macOS Sonoma)

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | Die App |
| `quelle.js` | Liest Meldungen und Events ein |
| `update.py` | Holt die Feeds |
| `news.json` | Meldungen (wird täglich erzeugt) |
| `events.json` | Events, von Hand gepflegt |
| `manifest.webmanifest`, `icon-*.png` | Installation als App |
| `sw.js` | Zeigt ohne Netz die letzte Kopie |
| `workflow-news.yml` | Vorlage für den täglichen Lauf |

## Anpassen
- **Weitere Quellen:** in `update.py` bei `FEEDS` ergänzen.
- **Events:** neue Einträge in `events.json` mit `name`, `start`, `end`, `city`, `points`, `url`.

## Hinweise
- Favoriten und Post-its werden nur im jeweiligen Browser gespeichert.
- Die Rechte an den verlinkten Artikeln liegen bei den jeweiligen Medien.
- GitHub kann zeitgesteuerte Läufe in länger inaktiven Repositories pausieren. Dann unter **Actions** wieder aktivieren.
