# Backrooms: The Forgotten Descent – Download-Repo

Dieses Repo ist die Update-Quelle des Launchers. Der Launcher liest von hier die Datei `versions.json` und lädt die Zip-Teile der Spiel-Builds. Spieler laden nichts hoch. Alles in diesem Repo ist öffentlich.

## Aufbau

```
versions.json                       Manifest: neueste Version und alle Versionen mit Prüfsummen
<version>/                          z. B. 0.1.0/
  backrooms-<version>-linux.zip.001
  backrooms-<version>-linux.zip.002 (nur wenn nötig)
  backrooms-<version>-windows.zip.001
launcher/
  launcher-versions.json            Manifest für Updates des Launchers selbst
  <version>/                        z. B. 1.1.0/
    launcher-<version>-linux.AppImage.001 (…002 usw.)
    launcher-<version>-windows-setup.exe.001 (…002 usw.), die Installations-Exe für Windows
README.md
LICENSE
```

`versions.json` wird vom Publish-Skript geschrieben und nie von Hand bearbeitet.

Pro Version gibt es drei Einträge: `linux` (nativ), `windows` und `linux-proton`. Der Eintrag `linux-proton` ist die Windows-Version für Linux-Spieler, die sie über Proton starten (nur damit läuft NVIDIA DLSS). Er zeigt auf dieselben Zip-Teile wie `windows`, im Repo liegt also nichts doppelt.

## Versionierung

- Format `x.y.z` (SemVer, nur Zahlen, z. B. `0.1.0`). Die Nummer muss der `bundleVersion` in `ProjectSettings/ProjectSettings.asset` des Spielprojekts entsprechen. Sie wird vor dem Bauen gesetzt.
- **Patch** (`0.1.0` → `0.1.1`): Fehlerbehebungen, keine neuen Inhalte.
- **Minor** (`0.1.1` → `0.2.0`): neue Level, Features oder größere Inhalte.
- **Major** (`→ 1.0.0`): nur nach ausdrücklicher Absprache mit dem Nutzer.
- Eine veröffentlichte Version wird nie überschrieben oder geändert. Ist ein Build fehlerhaft, wird eine neue, höhere Version veröffentlicht.
- Im Repo liegt immer nur die neueste Version. Sobald eine neue Version für alle Plattformen vorliegt, werden ältere Versionen gelöscht (Ordner und Eintrag in `versions.json`). Das macht das Publish-Skript automatisch. Der Launcher braucht nur `latest`, um Updates zu erkennen.
- Linux, Windows und Linux-Proton bekommen dieselbe Versionsnummer. Für jede Version werden alle drei Einträge veröffentlicht. Fehlt eine Plattform bei der neuesten Version, bekommt deren Launcher kein Update.
- `latest` in `versions.json` ist automatisch die höchste Version, für die mindestens eine Plattform vorliegt.

## Ablauf zum Hochladen

1. Nur wenn der Nutzer ausdrücklich „bilden“ bzw. „builden“ sagt, wird das Spiel gebaut. Der Build liegt danach unter `~/Schreibtisch/backrooms-build/Linux` und `~/Schreibtisch/backrooms-build/Windows`.
2. Die Version im Spielprojekt setzen (`bundleVersion`), passend zur Versionsregel oben.
3. Im Launcher-Projekt (Backrooms-The-Forgotten-Descent-Launcher) für jede Plattform das Publish-Skript aufrufen:

   ```bash
   node scripts/publish-game.js --version 0.1.0 --platform linux \
     --build ~/Schreibtisch/backrooms-build/Linux \
     --repo <Pfad zu diesem Repo>

   node scripts/publish-game.js --version 0.1.0 --platform windows \
     --build ~/Schreibtisch/backrooms-build/Windows \
     --repo <Pfad zu diesem Repo>

   node scripts/publish-game.js --version 0.1.0 --platform linux-proton \
     --repo <Pfad zu diesem Repo>
   ```

   Das Skript packt den Build als Zip, teilt ihn in Stücke bis 90 MB und aktualisiert `versions.json`. Es braucht das Programm `zip` (Linux).
4. Prüfen: `versions.json` hat `latest` auf der neuen Version, alle Plattformen haben Einträge und `parts` zeigt auf existierende Dateien.
5. `git status` und `git diff --stat` ansehen. Danach dem Nutzer Bescheid sagen.
6. Commit und Push **nur nach ausdrücklicher Zustimmung des Nutzers**. Commit-Nachricht: `Release <version> (linux, windows)`.

## Dateigrößen

- GitHub nimmt keine Datei über 100 MB an. Deshalb werden die Zips in Teile bis 90 MB gesplittet. Die Teile nicht von Hand erstellen und kein Git LFS verwenden.
- Nur die Zip-Teile und `versions.json` hochladen. Nicht hochladen: Unity-Projektdateien, den Ordner `BackroomsTheForgottenDescent_BackUpThisFolder_ButDontShipItWithYourGame`, `.desktop`-Dateien, Screenshots oder Logs.

## Regeln für Claude-Instanzen in diesem Repo

- Nie eigenmächtig committen oder pushen. Erst den Nutzer fragen. Eine Zustimmung gilt nur für den genannten Vorgang.
- Keine neuen Branches anlegen. Arbeiten auf `main`.
- Bestehende Versionsordner nie ändern. Ältere Versionen löscht nur das Publish-Skript, sobald die neue Version komplett ist.
- `versions.json` nicht von Hand bearbeiten, immer das Publish-Skript verwenden.
- Keine Zugangsdaten, Tokens oder persönlichen Daten in Dateien oder Commits.
- Keine Commit-Zeilen wie `Co-Authored-By` hinzufügen, außer der Nutzer verlangt sie.

## Was der Launcher damit macht

Der Launcher lädt regelmäßig `versions.json`. Ist `latest` höher als die installierte Version, zeigt er ein Update an. Die Installation landet im gewählten Ordner. Ältere Versionen löscht der Launcher nach einem erfolgreichen Update lokal. Im Repo liegt nur die neueste Version.

## Launcher-Updates

Der Launcher aktualisiert sich selbst. Dafür liest er `launcher/launcher-versions.json` (gleicher Aufbau wie `versions.json`). Ist dort eine höhere Version als die laufende, lädt er die Teile, prüft die Prüfsumme, ersetzt sich und startet neu.

- Hochladen mit `node scripts/publish-launcher.js` im Launcher-Projekt (siehe dessen README). Das Skript schreibt `launcher/launcher-versions.json` und den Ordner `launcher/<version>/` und entfernt ältere Launcher-Versionen, sobald die neueste beide Plattformen hat.
- Die Version muss der `version` in der `package.json` des Launchers entsprechen.
- Plattformen im Launcher-Manifest: `linux` (AppImage) und `windows-setup` (Installations-Exe, wird beim Selbstupdate still ausgeführt).
- Gleiche Regeln wie für das Spiel: nur Zip-/Datei-Teile und das Manifest hochladen, kein Git LFS, nichts von Hand im Manifest ändern, Commit und Push nur nach Zustimmung des Nutzers.
- Der Launcher liest Manifeste und Teile über die GitHub-API und fällt nur bei Fehlern auf `raw.githubusercontent.com` zurück. Dadurch sind neue Versionen sofort sichtbar.
