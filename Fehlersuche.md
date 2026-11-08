# Fehlersuche

Die häufigsten Fälle und was sie bedeuten.

## Oberfläche nicht erreichbar

- Läuft der Dienst? `systemctl --user status noah-web` (bzw. ohne `--user`, wenn als Systemdienst installiert).
- Hört er nur lokal? Standard ist `127.0.0.1:8790`. Von einem anderen Rechner brauchst du einen
  Tunnel oder HTTPS — siehe [Zugriff und Sicherheit](Zugriff-und-Sicherheit).
- `401` bedeutet: Token fehlt oder ist falsch. Aktuelle Adresse: `noah url`.

## Port belegt

noah vergibt Ports automatisch um belegte Bereiche herum. Meldet der Start trotzdem einen belegten
Port, belegt ein anderer Dienst ihn: `ss -tulpn | grep <port>`. Für eine neue Instanz Ports leer
lassen, dann sucht noah selbst.

## Server startet nicht / RCON verweigert

- Ist RCON in den Einstellungen aktiv und der Port richtig?
- Steht im Server-Log ein Fehler? Der Reiter **Übersicht** zeigt ihn mitlaufend.
- Unter Wine dauert der Start deutlich länger als nativ — auf „erfolgreich gestartet" im Log warten,
  nicht auf den Prozess allein.

## Nach einem ARK-Update läuft nichts mehr

Snapshots sind genau dafür da: zurückspielen, dann erneut aktualisieren. Vor jedem Update ein
Snapshot oder ein Backup — der Zeitplan kann beides automatisch.

## CPU zeigt mehr als 100 %

Die Kachel zeigt den **Anteil des Servers** (0–100 %), nicht die Summe über alle Threads. Was `top`
mit z. B. 750 % anzeigt, ist die Summe über Kerne; im Tooltip steht, wie viele Kerne das sind und
wie viel Prozent des Servers das entspricht.

## Selbst-Update sagt „aktuell", obwohl es Neues gibt

`noah self-update` vergleicht den installierten Stand mit dem Repository. Ist der Dienst alt, aber
die Version gleich, hilft ein Neustart der Dienste:

```bash
systemctl --user restart noah-web noah-supervise
```

## Zeitplan-Aufgabe lief nicht

- Steht die Aufgabe auf **an**?
- Sind Uhrzeit und Wochentage plausibel? (Tage leer = täglich, jede Aufgabe höchstens einmal pro Tag.)
- Läuft `noah-supervise`? Ohne ihn wird nichts ausgeführt.
- Fehlermeldungen stehen im Dienstprotokoll: `journalctl --user -u noah-supervise -n 50`.

## Wo liegen meine Daten

| Was | Wo |
|---|---|
| Instanzen | eigenes Verzeichnis pro Instanz (bei `noah init` angegeben) |
| Einstellungen der Oberfläche | `~/.config/noah/` |
| Token | `~/.config/noah/token` |
| Backups | beim Instanzverzeichnis (siehe Einstellungen) |
| Snapshots | beim Instanzverzeichnis |
