<div align="center">

# bounzy

**Bounce into any server.**

Selbst gehostetes Web-Gateway für **RDP, VNC, SSH und Telnet**: Server, VMs und Geräte direkt im Browser,
ohne Client-Software, ohne VPN-Client beim Techniker und ohne offene Ports beim Kunden.

[Installation](#in-5-minuten-installiert) · [Funktionen](#was-bounzy-kann) · [Bilder](#so-sieht-es-aus) ·
[Betrieb](docs/BETRIEB.md) · [API](docs/API.md) · [Releases](https://github.com/florianwilde/bounzy/releases)

<img src="docs/screenshots/uebersicht-dark.png" alt="Übersicht mit Ordnern, Favoriten, Suche und Erreichbarkeit" width="900" />

</div>

## Warum bounzy?

Wer viele Kunden oder Standorte betreut, jongliert mit RDP-Dateien, Passwortlisten, VPN-Clients und
Connection-Managern auf einzelnen Rechnern. bounzy bündelt das an **einer** Stelle, die Sie selbst betreiben:

- **Ein Link statt Software.** Verbindung anklicken, Sitzung läuft im Browser-Tab – am Arbeitsplatz, im
  Homeoffice, auf dem Tablet.
- **Passwörter bleiben auf dem Server.** Zugangsdaten liegen verschlüsselt im Tresor und werden nie an den
  Browser geschickt. Techniker verbinden sich, ohne das Passwort je zu sehen.
- **Nachvollziehbar.** Wer hat sich wann womit verbunden? Audit-Log, Aufzeichnung mit Volltextsuche und
  Live-Mitansehen beantworten das.
- **Ihre Daten, Ihr Server.** Läuft auf Ihrer Hardware als Proxmox-Container oder mit Docker Compose. Keine
  Cloud, kein Konto bei einem Anbieter.

## Was bounzy kann

**Verbinden**

- RDP (auch mehrere Monitore und Hyper-V-Konsole), VNC, SSH, Telnet und Proxmox-VM-Konsolen
- Web-Oberflächen von Switches, Druckern & Co. in einem abgeschotteten Remote-Browser
- Zwischenablage in beide Richtungen, Dateibrowser (SFTP und RDP-Laufwerk), Wake-on-LAN
- Tabs und Kacheln, parallele Eingabe in mehrere SSH-Sitzungen, Schnipsel für wiederkehrende Befehle
- Übersicht mit Ordnern, Favoriten, Tags, Erreichbarkeit und Strg+K-Suche – auch auf Telefon und Tablet

**Absichern**

- Anmeldung per SSO (OIDC, z. B. authentik), Passkeys oder lokale Konten mit TOTP
- Rollen Admin, Techniker und Nur lesen – je Mandant, Ordner oder Verbindung
- Verschlüsselter Tresor, Zugangsdaten je Ordner vererbt oder persönlich je Benutzer
- Vier-Augen-Freigabe für kritische Systeme, Gastlinks für externe Dienstleister
- Hinweis bei Anmeldungen außerhalb der Geschäftszeiten, E-Mail-Benachrichtigungen

**Nachvollziehen**

- Sitzungsaufzeichnung (verschlüsselt) mit Zeitleiste und Volltextsuche in SSH-Sitzungen
- Live-Sitzungen: mitansehen, beenden oder per Link teilen – mit sichtbarem Hinweis für den Nutzer
- Audit-Log mit Filtern und CSV-Export, Webhooks und REST-API

**Betreiben**

- Mehrere Mandanten mit eigenem Branding und eigener Domain (ideal für IT-Dienstleister)
- Standort-Gateways beim Kunden: Registrierung per Einmal-Token, auf Wunsch ganz ohne VPN
- Import aus Royal TS, mRemoteNG, Apache Guacamole, Remote Desktop Manager, `.rdp` und CSV
- Updates mit einem Klick aus der Weboberfläche, Backup und Wiederherstellung eingebaut

## So sieht es aus

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/sitzung-ssh.png" alt="SSH-Sitzung im Browser" /><br /><sub>SSH-Sitzung im Browser mit Sitzungsmenü</sub></td>
    <td width="50%"><img src="docs/screenshots/sitzungen-tabs.png" alt="Mehrere Sitzungen als Tabs" /><br /><sub>Mehrere Sitzungen als Tabs oder Kacheln</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/live-liste.png" alt="Live-Sitzungen" /><br /><sub>Live-Sitzungen: mitansehen, beenden, teilen</sub></td>
    <td><img src="docs/screenshots/aufnahme-wiedergabe.png" alt="Wiedergabe einer Aufnahme" /><br /><sub>Aufnahme mit Zeitleiste und durchsuchbarem Text</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/proxmox-vms.png" alt="Proxmox-VMs abgleichen" /><br /><sub>Proxmox: VMs abgleichen und direkt verbinden</sub></td>
    <td><img src="docs/screenshots/gateway-registrierung.png" alt="Standort-Gateway registrieren" /><br /><sub>Standort-Gateway per Einmal-Token</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/freigaben-seite.png" alt="Vier-Augen-Freigabe" /><br /><sub>Vier-Augen-Freigabe für kritische Verbindungen</sub></td>
    <td><img src="docs/screenshots/branding-editor-vorschau.png" alt="Branding mit Live-Vorschau" /><br /><sub>Branding je Mandant mit Live-Vorschau</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/rechte-benutzer-dark.png" alt="Benutzer und Rechte" /><br /><sub>Benutzer, Rollen und Rechte</sub></td>
    <td><img src="docs/screenshots/import-vorschau.png" alt="Import aus Royal TS" /><br /><sub>Umzug aus Royal TS & Co. mit Vorschau</sub></td>
  </tr>
</table>

## In 5 Minuten installiert

### Proxmox VE (empfohlen)

Auf dem Proxmox-Host (ab Version 8) als root:

```bash
bash -c "$(curl -fsSL https://github.com/florianwilde/bounzy/releases/latest/download/lxc.sh)"
```

Das Skript fragt Container-ID, Speicher, Netzwerk und Ressourcen ab, legt einen **unprivilegierten
Debian-13-Container** an und installiert darin alles Nötige als systemd-Dienste – ohne Docker. Am Ende stehen
Adresse und Initialpasswort im Terminal. Ohne Rückfragen, z. B. mit fester IP:

```bash
BOUNZY_NONINTERACTIVE=1 IP=10.0.0.20/24 GW=10.0.0.1 BOUNZY_BASE_URL=https://bounzy.example.de bash -c "$(curl -fsSL https://github.com/florianwilde/bounzy/releases/latest/download/lxc.sh)"
```

Standort-Gateway beim Kunden: `BOUNZY_MODE=gateway` voranstellen – die fertigen Befehle zeigt bounzy beim
Registrieren eines Gateways an.

### Docker Compose

Linux-Host mit Docker ≥ 24 und Compose v2, davor ein Reverse Proxy mit TLS (Nginx Proxy Manager, Traefik,
NetBird …):

```bash
curl -fsSL https://github.com/florianwilde/bounzy/releases/latest/download/bounzy-compose.tar.gz | tar xz
```

```bash
cd bounzy && ./init.sh
```

`init.sh` erzeugt alle Geheimnisse und legt `.env` an. Dort mindestens `BOUNZY_BASE_URL` setzen, dann:

```bash
docker compose up -d
```

Den Reverse Proxy auf `http://<host>:8080` zeigen lassen (mit WebSocket-Unterstützung). Erste Anmeldung:
Benutzer `admin` mit dem Passwort aus `secrets/initial_admin_password` – danach werden ein neues Passwort und
TOTP verlangt.

> **Master-Key sichern!** `secrets/master_key` bzw. `/etc/bounzy/secrets/master_key` verschlüsselt alle
> Zugangsdaten. Ohne ihn sind sie nach einer Wiederherstellung verloren – getrennt vom Backup aufbewahren.

Alles Weitere – SSO, Standort-Gateways, Update, Backup, Mandanten-Domains, Fehlersuche – steht in der
**[Betriebsanleitung](docs/BETRIEB.md)**. Anmeldung über authentik: [docs/SSO-AUTHENTIK.md](docs/SSO-AUTHENTIK.md).

## Sicherheit in Kürze

- Zugangsdaten werden nur auf dem Server entschlüsselt (AES-256-GCM, Schlüssel je Mandant) und nie protokolliert.
- Der Browser bekommt nur ein kurzlebiges Einmal-Ticket – Host, Benutzer und Passwort kennt er nicht.
- Die Protokoll-Engine (guacd) ist nie öffentlich erreichbar; Standort-Gateways sprechen TLS mit gepinntem
  Zertifikat oder verbinden sich ausgehend.
- Jede Anmeldung, Sitzung, Freigabe und Änderung steht im Audit-Log.

## Lizenz

Proprietär, siehe [LICENSE](LICENSE). bounzy nutzt [Apache Guacamole](https://guacamole.apache.org/)
(`guacd`, `guacamole-common-js`, Apache-2.0) und weitere Drittkomponenten, siehe [NOTICE](NOTICE).
