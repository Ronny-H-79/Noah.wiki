# Zeitplan und Snapshots

Beides liegt im Reiter **Verwaltung** der Instanz.

## Zeitplan

Eine Aufgabe besteht aus: **Aktion**, **Uhrzeit**, **Wochentage**, optional **Text** und einem
Schalter **an/aus**.

| Aktion | Wirkung |
|---|---|
| Neustart | Countdown-Broadcast, dann regulärer Neustart |
| Start / Stop | Server starten oder anhalten |
| Update + Neustart | Steam-Update, danach Neustart |
| Backup | Welt sichern (`SaveWorld`, dann packen) |
| Welt speichern | `SaveWorld` ohne Neustart |
| Wilde Dinos löschen | `DestroyWildDinos` |
| Broadcast | Text im Spiel anzeigen |
| RCON-Befehl | freier Befehl |

Regeln:

- **Uhrzeit** im Format `05:00`. **Tage leer = täglich.**
- Jede Aufgabe läuft höchstens einmal pro Tag.
- Nur **Neustart** nutzt die Vorwarnzeit, alle anderen Aktionen laufen sofort.
- Ausgeführt werden die Aufgaben vom Überwachungsdienst `noah-supervise`, nicht von cron — so kennt
  er den Serverzustand und kann warnen.

## Backups

Backups entstehen als Zeitplan-Aufgabe (Aktion **Backup**) oder über **Jetzt sichern**. Vor dem
Packen wird die Welt gespeichert, damit der Stand vollständig ist. Wie viele Sicherungen behalten
werden, steht in den Einstellungen (ältere werden automatisch entfernt).

## Snapshots (Rollback)

Ein Snapshot ist eine **vollständige Kopie der Instanz** inklusive Mods — für den Fall, dass ein
ARK-Update die Installation zerschießt. Platzbedarf: rund 12 GB pro Snapshot.

- **Snapshot erstellen** sichert den aktuellen Stand.
- **Auto-Snapshots behalten** legt fest, wie viele automatische Stände aufbewahrt werden; die
  ältesten werden nach jedem neuen weggeräumt. Manuelle Snapshots bleiben unangetastet.
- Geplante Snapshots haben eigene Uhrzeiten (kommagetrennt, z. B. `04:00,16:00`, leer = keiner).

Nach einem kaputten Update: Snapshot zurückspielen, dann erst aktualisieren.
