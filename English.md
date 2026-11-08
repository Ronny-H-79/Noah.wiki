# noah — English (short version)

Server manager for **ARK: Survival Ascended** on Linux: start, stop, updates, mods, backups,
settings and player management — used in a **browser**.

> **Not an app for your PC — no Windows or macOS program.** noah runs as a service on the Linux
> server and is used in a browser: from your PC, laptop, tablet or phone, on your LAN or over VPN.
> You install it on the server **once**; after that there is nothing to download and no program to
> launch — just the address with a token.

## Quick start

```bash
git clone https://github.com/Ronny-H-79/Noah.git noah
cd noah
./install.sh --check     # check what is missing (changes nothing)
./install.sh             # install
noah wizard              # create an instance, download the server, set up the service
noah url                 # ready-made address including the token
```

The first start downloads about 12.4 GB of server files per instance.

Requirements: Linux, Python ≥ 3.10, Wine (ASA has no native Linux build), `curl`, `tar`.
On servers install as a dedicated user: `sudo ./install.sh --user noah`.

**Tested** (as of 8 November 2026, each with a running ARK ASA server): Ubuntu LTS 24.04.5
(Python 3.12.3, Wine 9.0) and Arch Linux / CachyOS (Python 3.14.9, Wine 11.21). Debian, Fedora and
openSUSE are supported by the installer too, but untested. 64-bit Wine is required.

## What it does

| Area | Function |
|---|---|
| **Instances** | any number of servers, own directory, automatic port picking |
| **Control** | start · stop · restart · update (with build check) · delete on the dashboard card |
| **Console** | common RCON commands as buttons plus a free input field |
| **Players** | list with SteamID, kick, ban, unban, whitelist |
| **Mods** | add/remove, active/inactive, images and descriptions from CurseForge |
| **Settings** | about 90 INI values as a form, grouped into 9 tabs, plus raw editors |
| **Backups** | save the world, restore, schedule, prune — `SaveWorld` before packing |
| **Snapshots** | full copy of an instance for rollback after a broken update |
| **Schedule** | restarts with countdown broadcast, automatic backups |
| **Monitoring** | CPU, RAM, players, uptime per instance, auto-restart after a crash |

Plain Python (standard library only), SteamCMD for installs and updates, Wine for the server
process, RCON for everything the server exposes.

## The interface

The dashboard shows the **New instance** box and a note at the top, one card per server below.
Each card has **Menu · Start · Restart · Update · Stop · Delete**. *Menu* opens the instance page
directly — no dropdown.

The instance page has four tabs:

| Tab | Content |
|---|---|
| **Overview** | metrics, live server log, control |
| **Settings** | INI values grouped by topic, plus raw editors for both ini files |
| **Mods** | active and inactive mods, CurseForge search |
| **Management** | commands, players, whitelist/bans, cluster, snapshots, notifications, schedule |

CPU on a card is the **server's share** (0–100 %); which core count that is, and the total across
threads, is in the tooltip.

Stop goes in order on purpose: `SaveWorld` → `DoExit` → `SIGTERM` → `SIGKILL`.

## Schedule and snapshots

A task is: action, time (`05:00`), weekdays, optional text, on/off. **No days selected = daily**,
each task runs at most once per day. Actions: restart, start, stop, update + restart, backup, save
world, destroy wild dinos, broadcast, RCON command. Only *restart* uses the warning countdown.

A snapshot is a **full copy of the instance including mods** (~12 GB each) — the way back after an
ARK update breaks the install. Automatic snapshots are pruned to the number you set; manual ones
are kept.

## Mods

Add by mod ID or search CurseForge. A key is optional (create one at
<https://console.curseforge.com>); without it the search is less reliable. The CurseForge API
returns **at most 50 results per query** — the UI shows the loaded count next to the total
(e.g. "50 / 7,291 results"), so narrow the term for more.

## Access and security

The UI is an **admin console**: whoever has the token can start, stop and delete servers, add mods,
create backups and send any server command. Treat the link like a password.

The token lives in `~/.config/noah/token` (mode `0600`) and appears in the URL:
`http://127.0.0.1:8790/?token=…`. Requests without a valid token get `401`.

From another machine, use an SSH tunnel (only SSH has to be open):

```bash
ssh -N -L 8790:127.0.0.1:8790 user@server
```

For permanent access put nginx with HTTPS in front and keep noah on `127.0.0.1`. Binding to
`0.0.0.0` sends the token unencrypted over the network — only for a trusted network.

New token: `rm ~/.config/noah/token` and restart the service.

## Troubleshooting

- **UI not reachable** — is `noah-web` running? It listens on `127.0.0.1:8790` by default.
  `401` means a missing or wrong token: `noah url`.
- **RCON refused** — RCON must be enabled in the settings and the server actually started; under
  Wine the start takes a while, wait for "successfully started" in the log.
- **Nothing works after an ARK update** — restore a snapshot, then update again.
- **CPU above 100 %** — the card shows the server's share; the sum over threads is in the tooltip.
- **Schedule did not run** — task switched on? `noah-supervise` running? See
  `journalctl --user -u noah-supervise -n 50`.

## More

- [README](https://github.com/Ronny-H-79/Noah/blob/main/README.md) · [Features](https://github.com/Ronny-H-79/Noah/blob/main/docs/funktionen.md) · [Access](https://github.com/Ronny-H-79/Noah/blob/main/docs/zugriff.md) · [Operations](https://github.com/Ronny-H-79/Noah/blob/main/docs/betrieb.md) · [Technical](https://github.com/Ronny-H-79/Noah/blob/main/docs/technik.md)
- [Changelog](https://github.com/Ronny-H-79/Noah/blob/main/CHANGELOG.en.md)
- Discord: [Ark-ASA-ASE-Hilfe](https://discord.gg/ark-ase-asa-hilfe)
