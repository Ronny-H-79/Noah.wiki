# Installation

noah läuft **auf dem Linux-Server**, auf dem später auch die ARK-Server laufen.

## Voraussetzungen

- Linux (getestet auf Ubuntu/Debian, läuft auch auf Arch und Fedora)
- Python ≥ 3.10
- Wine (für den ARK-Serverprozess — ASA hat keinen nativen Linux-Build)
- `curl` und `tar`
- Platz: rund 12,4 GB pro Instanz, plus Platz für Backups und Snapshots

**Getestet** (Stand 8. November 2026, jeweils mit laufendem ARK-ASA-Server):

| System | Version | Umgebung |
|---|---|---|
| Ubuntu LTS | 24.04.5 | Python 3.12.3, Wine 9.0 |
| Arch Linux (CachyOS) | aktuell | Python 3.14.9, Wine 11.21 |

Debian, Fedora und openSUSE unterstützt der Installer ebenfalls (`apt`, `dnf`, `zypper`), dort ist
noah aber noch nicht durchgetestet. Nötig ist 64-Bit-Wine (der ARK-Server ist ein Windows-Build).

Der Installer prüft das mit `./install.sh --check` und installiert fehlende Pakete auf Wunsch
(`pacman`, `apt`, `dnf`, `zypper`). SteamCMD lädt er selbst nach. Root-Rechte braucht nur das
Nachinstallieren von Wine.

## Installieren

```bash
git clone https://github.com/Ronny-H-79/Noah.git noah
cd noah
./install.sh --check
./install.sh
```

Als eigener Benutzer (empfohlen auf Servern):

```bash
sudo ./install.sh --user noah
```

Dabei passiert: Benutzer anlegen (falls nötig), Installation nach `~/.local/share/noah`,
Startbefehl nach `~/.local/bin/noah`, Weboberfläche als Benutzerdienst, `loginctl enable-linger`,
damit der Dienst ohne Anmeldung startet.

## Erste Instanz

```bash
noah wizard
```

Der Assistent fragt nach Name, Karte, Ports und Admin-/RCON-Passwort, lädt die Serverdateien und
richtet den Überwachungsdienst ein. Alternativ von Hand:

```bash
noah init --name test --dir ~/arkserver-test --map Ragnarok_WP --port 7790 --rcon-port 27025
noah update
```

## Dienste

| Dienst | Aufgabe |
|---|---|
| `noah-web` | Weboberfläche (Vorgabe `127.0.0.1:8790`) |
| `noah-supervise` | Auto-Restart, Zeitplan, Backups, Health-Check |

Beide laufen als Benutzerdienste, wenn mit `--user` installiert wurde:

```bash
systemctl --user status noah-web
systemctl --user restart noah-web
```

## Adresse holen

```bash
noah url
```

Gibt die fertige Adresse inklusive Token aus, z. B. `http://127.0.0.1:8790/?token=…`. Von einem
anderen Rechner aus braucht es einen Tunnel oder HTTPS — siehe [Zugriff und Sicherheit](Zugriff-und-Sicherheit).

## Aktuell halten

```bash
noah self-update    # holt die neueste Fassung und startet die Dienste neu
noah version        # zeigt Version und ob ein neuer Stand verfügbar ist
```

Der Selbst-Update baut das neue Paket neben dem alten und tauscht es aus; schlägt etwas fehl, bleibt
der alte Stand lauffähig.
