# Bedienung

Alles läuft im Browser. Die Adresse kommt von `noah url` und enthält den Token.

## Dashboard

Oben die beiden Kästen **Neue Instanz** und **Hinweis**, darunter eine Karte pro Server.

Auf jeder Karte: Name, Karte, Port, RCON-Port, Build, Größe, CPU (Anteil des Servers, 0–100 %),
RAM, Spieler, Laufzeit, ein kleiner Verlauf und die Knöpfe **Menü · Start · Restart · Update · Stop · Löschen**.

- **Menü** führt direkt in die Instanz (nicht in ein Dropdown).
- CPU zeigt den Anteil des **Servers**; wie viele Kerne das sind, steht im Tooltip. Die Summe über
  alle Threads (in `top` z. B. 750 %) steht bewusst nicht in der Kachel.
- Das Server-Log wird nur bei laufender Instanz eingeblendet.

## Instanzseite

Vier Reiter:

| Reiter | Inhalt |
|---|---|
| **Übersicht** | Kennzahlen, Server-Log (durchlaufend), Steuerung |
| **Einstellungen** | INI-Werte als Formular, nach Themen in Reitern gruppiert; dazu Roh-Editor für `GameUserSettings.ini` und `Game.ini` |
| **Mods** | aktive und inaktive Mods, Suche über CurseForge, Bilder und Beschreibungen |
| **Verwaltung** | Befehle, Spieler, Whitelist/Bans, Cluster, Snapshots, Benachrichtigungen, Zeitplan |

## Einstellungen

Rund 90 INI-Werte, aufgeteilt in Reiter: *Server & Zugang*, *Spiel & Tempo*, *PvP & Regeln*,
*Strukturen & Verfall*, *Dinos & Zucht*, *Transfer & Cluster*, *Anzeige*, *MOTD*, *Game.ini*.

- Jedes Feld nennt den echten INI-Namen und den Standardwert darunter.
- Der zuletzt gewählte Reiter bleibt gemerkt.
- **Speichern** schreibt alle Werte der Instanz; Änderungen greifen beim nächsten Start (die Seite
  sagt es an der Stelle).

## Befehle und Spieler

Im Reiter **Verwaltung** liegen die häufigsten RCON-Befehle als Knöpfe (Welt speichern, Dinos
speichern, Broadcast, MOTD, Tageszeit, wilde Dinos löschen, Spielerliste, Chat abrufen) und ein
freies Feld für alles andere. Daneben die Spielerliste mit Kick, Ban und Whitelist.

## Start und Stop

- **Start** startet die Instanz und wartet, bis der Server antwortet.
- **Stop** geht bewusst der Reihe nach vor: `SaveWorld` → `DoExit` → `SIGTERM` → `SIGKILL`.
  Ein hartes Beenden ohne Speichern kostet den Fortschritt seit dem letzten Autosave.
- **Restart** nutzt die eingestellte Vorwarnzeit mit Countdown im Spiel.
- **Update** prüft erst den Steam-Build und lädt nur, wenn es etwas Neues gibt.

## Sprache

Deutsch und Englisch, umschaltbar oben rechts oder per `noah lang de` / `noah lang en`.
