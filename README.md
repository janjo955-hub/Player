# Mein IPTV – Android-Projekt

Ein einfacher Android-TV-fähiger M3U/M3U8-Player als Android-Studio-Projekt.

## Funktionen
- M3U/M3U8-Playlist per URL laden
- Playlist-Datei über Android-Dateiauswahl laden (auch USB, wenn der Stick im Dateiauswahldialog erscheint)
- Senderliste durchsuchen
- Live-Wiedergabe über AndroidX Media3 / ExoPlayer
- Android-TV-Launcher-Eintrag

## APK über GitHub Actions bauen
1. Den Inhalt dieses ZIP-Archivs in ein GitHub-Repository hochladen. Der Ordner `MeinIPTV` muss im Repository-Hauptverzeichnis liegen.
2. Auf GitHub den Tab **Actions** öffnen.
3. Falls gefragt, **I understand my workflows, go ahead and enable them** auswählen.
4. Den Workflow **Build Mein IPTV APK** öffnen und **Run workflow** drücken. Alternativ startet er nach einem Push automatisch.
5. Nach erfolgreichem Lauf den Build öffnen und unter **Artifacts** `Mein-IPTV-debug-APK` herunterladen und entpacken. Darin liegt `app-debug.apk`.

## Hinweise
- Es sind keine Sender oder Playlists enthalten. Verwende nur legale Playlist-URLs bzw. Inhalte, für die du eine Berechtigung hast.
- EPG, Favoriten und grafische Senderlogos sind noch nicht eingebaut.
