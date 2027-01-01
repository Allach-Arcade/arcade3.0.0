# 🕹️ Nova-Villa Spielhalle (`allach/arcade2`)

Eine moderne, voll ausgestattete **Arcade-Spielhallen-Extension für phpBB 3.3+** mit nativem **Ruffle-Flash-Emulator**, **HTML5-Unterstützung**, universeller **v32 / ibp32 / SMF / Arcade Highscore-Speicherung**, **5-Minuten-Anti-Spam-Sperre**, **ACP-Verwaltung**, **Turnieren**, **Aufgabe des Tages** und **Spieler-Rängen**.

---

## ✨ Highlights & Funktionen

### 🎮 Spielhalle & Portal
* **Tausende Spiele übersichtlich organisiert:** Automatische Kategorisierung (Action, Geschick, Puzzle, Sport, Rennen, Casino, Abenteuer, Klassiker) + **A–Z-Index**, Volltextsuche und Sortierung (*A–Z, Beliebteste, Neueste, Höchster Rekord*).
* **Ruffle Flash-Integration & HTML5:** Spielt klassische `.swf`-Spiele (inklusive `v32`, `ibp32`, `LGv32` und automatischer `gamedata`-Unterstützung) sowie moderne HTML5-Spiele direkt im Browser – inklusive **Vollbild-Modus**.
* **Universelle Highscore-Speicherung:** Unterstützt `v32arcade.php`, `index.php?act=Arcade`, `newscore.php`, `proarcade.php`, `?params=`-Hex-Submits sowie moderne JSON-Submits.
* **⏱️ 5-Minuten-Anti-Spam-Sperre mit Live-Countdown:** Nach jeder gewerteten Partie ist das jeweilige Spiel für 5 Minuten gegen Punkte-Spam gesperrt; auf der Spielkarte läuft ein sekundengenauer Live-Countdown (`⏳ Sperre (04:59)`), der nach Ablauf automatisch wieder auf *Jetzt spielen* umschaltet.
* **10-Sekunden-Rekord-Banner & Konfetti:** Feiert neue Spielhallen-Rekorde mit automatischem Countdown-Banner und Konfetti-Animation.
* **🎯 Aufgabe des Tages:** Täglich wechselndes Highlight-Spiel mit Tages-Spitzenreiter und **+50 Punkte Tages-Bonus**.
* **👑 Meine Kronen & Spieler-Statistiken:**
  * **1-Klick-Filter „👑 Meine Kronen“:** Zeigt sofort alle Spiele an, in denen der Spieler aktuell den 1. Platz hält.
  * Eigene Spieler-Leiste mit **Rängen & Abzeichen** (*🌱 Neuling*, *🥉 Arcade-Einsteiger*, *🥈 Highscore-Jäger*, *🥇 Spielhallen-Meister*, *👑 Nova-Villa Legende*).
  * **❤️ Favoriten**, **🕒 Zuletzt gespielt** (letzte 30 Partien) und **⭐ Dein Rekord** direkt auf jeder Spielkarte.
  * **👑 Hall of Fame**, **🥂 Live-Ticker**, **Top-10 Bestenlisten** und **Kommentar-System** pro Spiel.

### ⚙️ ACP-Verwaltung (`Erweiterungen → Nova-Villa Spielhalle`)
* **Freier Spielhallen-Name** & optionales **Punkte-/Währungssystem** (Einsatz, Teilnahme-Belohnung, Rekord-Bonus – kompatibel mit `user_points` oder internem Punktekonto).
* **Turnier-System:** Turniere für beliebige Spiele mit Preisgeld und Laufzeit starten oder beenden.
* **Spiele-Importer & Wartung:**
  * Einzelne `.zip`-Spielpakete im ACP hochladen und entpacken.
  * **Ordner-Scanner:** Liest neue `.swf`- und `.html`-Spiele inklusive Metadaten (`.php` / `game-info.xml`) und Vorschaubildern automatisch ein.
  * **🚨 Defekt-Meldungen:** Mitglieder können defekte Spiele melden; Admins sehen die Meldungen direkt im ACP.
  * **🧹 Punkte zurücksetzen:** Einzelne Spiel-Highscores oder alle Test-Punkte der Spielhalle mit einem Klick auf `0` setzen.

---

## 📦 Installation

1. Kopiere den gesamten Ordner `arcade2` nach:
   ```text
   /ext/allach/arcade2/
   ```
2. *(Optional für maximale Kompatibilität mit älteren v32-Flash-Spielen)* Kopiere die Datei `v32arcade.php` in das Hauptverzeichnis deines phpBB-Forums (neben `index.php` und `app.php`).
3. Melde dich im **Administrations-Bereich (ACP)** deines phpBB-Forums an.
4. Gehe zu **Anpassen → Erweiterungs-Verwaltung → Erweiterungen verwalten**.
5. Suche nach **Nova-Villa Spielhalle (`allach/arcade2`)** und klicke auf **Aktivieren**.
6. Leere unter **Allgemein → Cache leeren** einmal den Foren-Cache.

---

## 🎮 Spiele hinzufügen

### Variante A: Massen-Import über FTP
1. Lade deine entpackten Spieleordner per FTP in das Verzeichnis:
   ```text
   /ext/allach/arcade2/games/
   ```
2. Öffne im **ACP → Erweiterungen → Nova-Villa Spielhalle verwalten**.
3. Klicke auf **„🔍 Ordner scannen & neue Spiele einlesen“**.

### Variante B: Einzelnes Spiel als `.zip` im ACP hochladen
1. Wähle im **ACP → Erweiterungen → Nova-Villa Spielhalle verwalten** unter *Spiele importieren* eine `.zip`-Datei aus und klicke auf **„ZIP hochladen“**.
2. Klicke anschließend auf **„🔍 Ordner scannen & neue Spiele einlesen“**.

### Spiele mit `gamedata` (`ibp32` / `LGv32`)
Anfragen an `arcade/gamedata/<spielname>/<spielname>.txt` werden automatisch bedient. Falls ein Spiel eine individuelle Score-Variable (z. B. `_root.cd` oder `_root.cash`) benötigt, lege eine Textdatei unter:
```text
/ext/allach/arcade2/games/gamedata/<spielname>/<spielname>.txt
```
ab (z. B. `&scoreVar=_root.cash&`).

---

## 🛠️ Systemvoraussetzungen

* **phpBB:** `3.3.0` oder neuer
* **PHP:** `7.4` bis `8.3+`
* **Datenbank:** MySQL / MariaDB

---

## 📄 Lizenz

Veröffentlicht unter der **GNU General Public License v2 (GPL-2.0)**.
