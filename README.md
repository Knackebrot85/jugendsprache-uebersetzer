# Jugendsprech – Jugendsprache übersetzen

Web-App (PWA): übersetzt Jugendsprache, Sprüche und Emojis in Hochdeutsch oder Schweizerdeutsch – und umgekehrt.

- **Übersetzen:** Jugend → Standard/Mundart und zurück, mit Erklärung jedes Begriffs
- **Emojis:** Text mit Emojis verzieren oder nur mit Emoji antworten (mit Warnungen, z. B. 👍)
- **Wörterbuch:** Wörter, Sprüche, Emojis mit Bedeutung, Herkunft, «seit wann»
- **Jugendwörter nach Jahren:** Deutschland seit 2008, Schweiz seit 2026

## Dateien
| Datei | Inhalt |
|---|---|
| `index.html` | die ganze App |
| `wortliste.json` | alle Einträge (hier neue Wörter ergänzen) |
| `sw.js` | Offline-Speicher (bei Änderungen Versionsnummer erhöhen) |
| `manifest.webmanifest`, `icon-*.png` | App-Name und Icon für den Home-Bildschirm |

Daten bleiben im Browser (Einstellungen, Favoriten). Keine Anmeldung, keine Personendaten.
