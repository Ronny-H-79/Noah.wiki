# noah — Wiki

[Deutsch](Home) · [English (short version)](English)

Servermanager für **ARK: Survival Ascended** auf Linux. Start, Stop, Updates, Mods, Backups,
Einstellungen und Spielerverwaltung — bedient im **Browser**.

> **Keine App für deinen PC — kein Windows- oder macOS-Programm.** noah läuft als Dienst auf dem
> Linux-Server und wird im Browser bedient: vom PC, Notebook, Tablet oder Handy, im Heimnetz oder über
> VPN. Auf dem Server installierst du es **einmal**; danach gibt es nichts mehr herunterzuladen und
> kein Programm zu starten — nur die Adresse mit Token.

## Schnellstart

```bash
git clone https://github.com/Ronny-H-79/Noah.git noah
cd noah
./install.sh --check     # prüfen, was fehlt (ändert nichts)
./install.sh             # installieren
noah wizard              # Instanz anlegen, Server laden, Dienst einrichten
noah url                 # fertige Adresse inklusive Token
```

Der erste Start lädt rund 12,4 GB Serverdateien pro Instanz.

[![Ubuntu 24.04](https://raw.githubusercontent.com/Ronny-H-79/Noah/main/docs/badges/ubuntu.svg)](Installation)
[![Arch](https://raw.githubusercontent.com/Ronny-H-79/Noah/main/docs/badges/arch.svg)](Installation)
[![Debian](https://raw.githubusercontent.com/Ronny-H-79/Noah/main/docs/badges/debian.svg)](Installation)
[![Fedora](https://raw.githubusercontent.com/Ronny-H-79/Noah/main/docs/badges/fedora.svg)](Installation)
[![openSUSE](https://raw.githubusercontent.com/Ronny-H-79/Noah/main/docs/badges/opensuse.svg)](Installation)

## Seiten

| Seite | Inhalt |
|---|---|
| [Installation](Installation) | Voraussetzungen, Installer, Instanz anlegen, Dienste |
| [Bedienung](Bedienung) | Dashboard, Instanzseite, Steuerung, Einstellungen mit Reitern |
| [Zeitplan und Snapshots](Zeitplan-und-Snapshots) | Aufgaben nach Uhrzeit und Wochentag, Rollback nach kaputtem Update |
| [Mods](Mods) | Suche über CurseForge, API-Key, die 50-Treffer-Grenze |
| [Zugriff und Sicherheit](Zugriff-und-Sicherheit) | Token, SSH-Tunnel, HTTPS, was der Token bedeutet |
| [Fehlersuche](Fehlersuche) | Bekannte Stolperfallen und was sie bedeuten |
| [English (short version)](English) | Everything essential on one page, in English |

## Was noah ist — und was nicht

**Ist:** ein Dienst auf deinem Linux-Server, der ARK-ASA-Server über SteamCMD installiert, sie über
Wine startet, per RCON steuert und alles in einer Weboberfläche zusammenfasst.

**Ist nicht:** ein Windows-Programm, ein Client, den Spieler installieren, oder eine Oberfläche bei
einem fremden Anbieter. Deine Daten bleiben auf deinem Server.

Reines Python (nur Standardbibliothek), SteamCMD für Installation und Updates, Wine für den
Serverprozess, RCON für alles, was der Server von außen anbietet.

## Weiterführend im Repository

- [README (deutsch)](https://github.com/Ronny-H-79/Noah/blob/main/README.de.md) · [English](https://github.com/Ronny-H-79/Noah/blob/main/README.md)
- [Funktionen](https://github.com/Ronny-H-79/Noah/blob/main/docs/funktionen.de.md) · [Zugriff](https://github.com/Ronny-H-79/Noah/blob/main/docs/zugriff.de.md) · [Betrieb](https://github.com/Ronny-H-79/Noah/blob/main/docs/betrieb.de.md) · [Technik](https://github.com/Ronny-H-79/Noah/blob/main/docs/technik.de.md)
- [Changelog](https://github.com/Ronny-H-79/Noah/blob/main/CHANGELOG.md)
- Discord: [Ark-ASA-ASE-Hilfe](https://discord.gg/ark-ase-asa-hilfe)
