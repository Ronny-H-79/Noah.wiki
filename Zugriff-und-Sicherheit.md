# Zugriff und Sicherheit

Die Oberfläche ist eine **Administrationskonsole**: Wer den Token hat, kann Server starten, stoppen
und löschen, Mods eintragen, Backups anlegen und über die Konsole beliebige Server-Befehle absetzen.
Behandle den Link wie ein Passwort.

## Der Token

Beim ersten Start erzeugt noah einen zufälligen Schlüssel und legt ihn in `~/.config/noah/token` ab
(Rechte `0600`). Die Adresse sieht so aus:

```
http://127.0.0.1:8790/?token=<dein-schluessel>
```

- Jeder Aufruf ohne gültigen Token endet mit `401`.
- Der Token wird in konstanter Zeit verglichen (kein Auslesen über Laufzeit).
- Er steht in der Adresse, also auch im Browserverlauf und in Lesezeichen. noah setzt
  `Referrer-Policy: no-referrer`, damit er beim Klick auf fremde Seiten nicht abfließt — beim
  Weitergeben eines Links geht er trotzdem mit.

**Neuen Token erzeugen:**

```bash
rm ~/.config/noah/token
systemctl --user restart noah-web     # bzw. systemctl restart noah-web
```

## Von einem anderen Rechner zugreifen

Drei Wege, aufsteigend nach Aufwand:

**1. SSH-Tunnel (empfohlen, nichts zu konfigurieren)**

```bash
ssh -N -L 8790:127.0.0.1:8790 nutzer@server
```

Danach im Browser `http://127.0.0.1:8790/?token=…`. Offen sein muss nur SSH — noah selbst öffnet
keinen Port nach außen.

**2. nginx mit HTTPS (für dauerhaften Zugriff)**

noah bleibt auf `127.0.0.1`, nginx reicht verschlüsselt weiter (z. B. `noah.example.de`). Dafür
braucht es eine Domain und ein Zertifikat.

**3. Direkt über IP und Port**

```bash
noah web --host 0.0.0.0 --port 8790
```

Damit wandert der Token **unverschlüsselt** über jede Zwischenstation — WLAN, Proxy, Anbieter,
Firmennetz. Wer ihn mitliest, hat Vollzugriff. Nur in einem vertrauenswürdigen Netz sinnvoll, nicht
im Internet.

## Was noah selbst absichert

Antworten tragen `nosniff`, `X-Frame-Options: DENY` und eine restriktive CSP, Mod- und Spieler-IDs
werden validiert, die Bild-Auslieferung kann das Verzeichnis nicht verlassen.

## Was noah nicht kann

Deinen Server absichern. Firewall, Systemupdates und ein starker SSH-Zugang bleiben deine Aufgabe.
