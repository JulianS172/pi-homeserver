# pi-homeserver

Ein Raspberry Pi 4 als Homeserver, über den ich Claude Code mit meinem Obsidian-Vault jederzeit und von überall per Remote Control nutze.

**Stand:** fertig (12.12.2026). Der Pi läuft seit dem 05.12.2026 rund um die Uhr.

## Ziel
Wenn ich in der Uni oder Bibliothek am iPad lerne, fehlt Claude im normalen Chat der Kontext: Er durchsucht alte Chats, und ich muss vieles neu erklären. Auf dem Pi läuft Claude Code direkt in meinem Obsidian-Vault. Er liest gezielt meine Notizen und die `CLAUDE.md` und trägt Ergebnisse direkt in den Vault ein. Ob das Token spart, messe ich, indem ich die gleiche Aufgabe einmal im Chat, einmal in Claude Code eingebe und den Verbrauch vergleiche.

Nutzen will ich das vom iPad, iPhone und aus jedem Browser (claude.ai/code), auch unterwegs, z. B. beim Warten auf Zug oder Bus. Dort will ich auch an meinen Programmierprojekten weiterarbeiten.

Lernen will ich, wie man einen Linux-Server von Grund auf einrichtet und betreibt:
- per SSH verbinden
- Programme installieren und als Dienste laufen lassen
- den Server gegen Angriffe absichern
- ihn stabil rund um die Uhr betreiben

## Hardware
| Komponente | Verbaut |
|---|---|
| Board | Raspberry Pi 4 Model B, 4 GB RAM |
| Speicher | microSD 16 GB (Toshiba Exceria) für den Start, später USB-SSD |
| Netzteil | offizielles Raspberry-Pi-Netzteil, USB-C, 5,1 V / 3 A |
| Gehäuse | offizielles Pi-4-Gehäuse, passiv gekühlt |
| Netzwerk | WLAN als Übergang, später LAN-Kabel direkt am Router |
| System | Raspberry Pi OS Lite (64-bit) |

### Warum ein Pi 4?
Der Pi 4 lag ungenutzt bei meinem Vater und kostet mich nichts. Neu kaufen lohnt sich gerade nicht. Wegen der Speicherkrise (KI-Rechenzentren kaufen RAM und Flash-Speicher auf) kosten:
- ein Pi 5 mit 4 GB rund 135 €
- ein Pi 5 mit 8 GB rund 190 €
- ein generalüberholter Mini-PC mit 16 GB (Lenovo ThinkCentre M80q Tiny) rund 225–250 €

Die Pi-Preise sind Händlerpreise vom 27.11.2026 ([raspberry.tips](https://raspberry.tips/raspberrypi-einsteiger/raspberry-pi-5-vs-pi-4-vergleich)) und gelten nur für die Platine, ohne Netzteil, Gehäuse und SSD. Der Mini-PC hat Netzteil und SSD schon dabei ([Notebookcheck](https://www.notebookcheck.com/Deal-Lenovo-ThinkCentre-Mini-PC-mit-16GB-RAM-zum-Sparpreis-dank-Refurbished-Rabatt.1357220.0.html), Angebot vom Juli 2026). Wie stark die Krise wirkt, zeigt der offizielle Listenpreis des Pi 5 mit 16 GB: 120 US-Dollar im Januar 2025, 385 US-Dollar seit November 2026 ([PCGH](https://www.pcgameshardware.de/Raspberry-Pi-Hardware-257637/News/5-16-gb-ram-preiserhoehung-385-dollar-1558655/)).

Claude Code braucht mindestens 4 GB RAM, einen 64-Bit-Prozessor und ein 64-Bit-System. Der Pi 4 erfüllt das knapp, solange ich nur die Kommandozeile nutze und keine Desktop-Oberfläche.

### Warum nicht einfach mein PC?
Remote Control liefe auch auf meinem Gaming-PC, aber der müsste dafür rund um die Uhr laufen. Grob geschätzt bei 0,35 €/kWh:

| Gerät | Leistung im Leerlauf | Verbrauch pro Jahr | Kosten pro Jahr |
|---|---|---|---|
| Raspberry Pi 4 | ca. 3 W | ca. 26 kWh | ca. 9 € |
| Gaming-PC (Ryzen 5 5600, RX 5700 XT) | ca. 50–70 W | ca. 440–610 kWh | ca. 150–215 € |

Rechnung: Leistung × 8760 h ÷ 1000 = kWh pro Jahr, mal Strompreis. Die Leistungswerte sind Schätzungen, nicht gemessen.

### Grenzen
- **RAM:** 4 GB sind genau das Minimum. Mehrere Claude-Sessions gleichzeitig werden eng.
- **Speicher:** Die microSD ist langsam und verschleißt im Dauerbetrieb. Den Umzug auf eine SSD habe ich bewusst weggelassen, siehe Phase 6.
- **Kühlung:** Im passiven Gehäuse kann der Pi heiß werden. Ab etwa 80 °C taktet er herunter.
- **Plattform:** Der Pi läuft mit Linux auf ARM. Windows-spezifische Programme wie meinen GameFocus kann Claude dort bearbeiten, aber nicht testen.

### Woran ich merke, dass er nicht mehr reicht
- `free -h` zeigt in der Spalte `available` dauerhaft fast 0, und der Swap wächst weiter.
- Im Systemprotokoll (`journalctl`) stehen Abstürze wegen Speichermangel (OOM).
- `vcgencmd get_throttled` meldet Drosselung, obwohl die Kühlung verbessert ist.

Wenn das bleibt, obwohl ich das Setup angepasst habe (zram, nur eine Session gleichzeitig), steige ich auf einen gebrauchten Mini-PC mit 16 GB um.

## Architektur

```mermaid
flowchart LR
    Handy["iPhone, iPad, Browser"] -- "claude.ai/code" --> A["Anthropic"]
    A <-- "Remote Control" --> C
    PC["PC mit Obsidian"] -- "Syncthing" --> T["Tailscale"]
    PC -- "SSH" --> T
    T --> S
    T --> C
    subgraph Pi["Raspberry Pi 4 (brain-pi)"]
        C["Claude Code als Dienst"] --> V[("Vault")]
        S["Syncthing"] --- V
    end
```

- **Claude Code** läuft auf dem Pi als systemd-Dienst direkt im Vault. Vom Handy, iPad oder Browser erreiche ich ihn über claude.ai/code. Die Verbindung läuft über Anthropic, am Router ist dafür nichts offen.
- **Syncthing** gleicht den Vault zwischen PC und Pi ab, direkt zwischen meinen Geräten über Tailscale, ohne Cloud.
- **Tailscale** brauche ich für SSH von unterwegs und für den Abgleich, am Router bleibt alles zu.

## Entscheidungen
- **Raspberry Pi OS Lite (64-bit):** Lite hat keine Desktop-Oberfläche. Die brauche ich nicht, weil ich den Pi nur per SSH steuere, und so bleibt mehr RAM für Claude Code: Nach dem ersten Start waren nur 189 MiB belegt. 64 Bit, weil Claude Code nur auf 64-Bit-Systemen läuft.
- **SSH nur mit Schlüssel:** Im Imager habe ich die Anmeldung per Public Key gewählt. Damit ist die Anmeldung per Passwort über SSH von Anfang an aus.
- **WLAN als Übergang:** Ein LAN-Kabel hatte ich noch nicht. Bis es da ist, hängt der Pi direkt im WLAN vom Router, nicht am Powerline-Adapter, der bei mir öfter ausfällt.
- **Updates automatisch, auch für den Kernel:** Ich will den Pi einfach laufen lassen und mich möglichst gar nicht mehr darum kümmern müssen. Das Risiko: Geht bei einem nächtlichen Update etwas schief, sitze ich in der Uni oder Bibliothek und komme nicht an Claude und meinen Vault. Claude hatte deshalb geraten, Kernel-Updates von Hand zu machen. Ich habe mich trotzdem für automatisch entschieden. Ist der Pi morgens nicht erreichbar, denke ich zuerst an ein Update. Geht gar nichts mehr, setze ich ihn mit dieser Anleitung neu auf.
- **Tailscale statt Portfreigabe am Router:** Mit einer Portfreigabe wäre SSH am Pi aus dem ganzen Internet erreichbar. Mit Tailscale bleibt am Router alles zu, und an den Pi kommen nur Geräte, die in meinem Tailscale-Konto angemeldet sind. Claude Code mit Remote Control braucht Tailscale nicht, das läuft über Anthropic. Tailscale brauche ich für SSH von unterwegs und später für eigene Dienste auf dem Pi.
- **Vault-Sync mit Syncthing:** Mir war wichtig, dass PC und Pi genau gleich sind, dass meine Daten bei mir bleiben und dass sich alles innerhalb von 2–3 Minuten abgleicht. Obsidian auf Handy oder iPad brauche ich nicht. Syncthing gleicht direkt zwischen meinen Geräten ab, ohne Cloud. Verworfen habe ich ein privates GitHub-Repo (meine Notizen lägen bei einem fremden Dienst), Obsidian Sync (Abo, und die App auf Handy und iPad brauche ich nicht) und Git mit dem Pi als Remote (umständlicher und langsamer). Der Nachteil: Eine Kopie außer Haus gibt es so nicht. Gelöschte oder geänderte Notizen hebt Syncthing auf dem PC als ältere Version auf, dazu kommt das Git-Backup am PC.
- **Claude Code über die apt-Quelle von Anthropic:** statt mit `curl | bash`. So läuft das Update von Claude Code nachts zusammen mit den anderen automatischen Updates.
- **Claude Code läuft als mein Benutzer:** Das war am schnellsten. Claude darf damit alles, was mein Benutzer darf. Deshalb gilt `sudo` nur noch im jeweiligen Terminal und nur mit Passwort (siehe Probleme & Lösungen), und alles, was etwas verändert, muss ich am Handy bestätigen. Ein eigener Linux-Benutzer nur für Claude wäre sicherer, siehe Fazit.
- **Höchstens 10 Chats gleichzeitig (`--capacity 10`):** Jeder ruhende Chat belegt auf dem Pi ca. 125 MiB RAM (gemessen: 1 Chat 402 MiB, 3 Chats 657 MiB). 10 Chats sind im schlimmsten Fall ca. 1,3 GB, das passt in die 4 GB. Alte Chats räume ich regelmäßig weg.

## Setup-Schritte
- [x] Phase 1: System installieren und per SSH verbinden
- [x] Phase 2: Updates und Absicherung
- [x] Phase 3: Tailscale
- [x] Phase 4: Vault-Sync
- [x] Phase 5: Claude Code mit Remote Control als systemd-Dienst
- ~~Phase 6: Umzug auf die SSD und Backups~~ (bewusst weggelassen, weil die SD-Karte bisher keine Probleme macht)
- [x] Phase 7: Doku fertigstellen

### Phase 1: System installieren und per SSH verbinden (05.12.2026)
1. **SSH-Schlüssel auf dem PC erzeugen** (PowerShell): `ssh-keygen -t ed25519 -C "julian-pc"`. Der private Schlüssel `id_ed25519` bleibt auf dem PC, der öffentliche `id_ed25519.pub` kommt auf den Pi.
2. **SD-Karte mit dem Raspberry Pi Imager beschreiben** (Version 2.0.8, installiert mit `winget install --id RaspberryPiFoundation.RaspberryPiImager`): Raspberry Pi OS Lite (64-bit), Hostname `brain-pi`, eigener Benutzer, WLAN mit Land DE, SSH mit meinem öffentlichen Schlüssel, Raspberry Pi Connect aus.
3. **Vor dem ersten Start prüfen:** Der Imager schreibt die Einstellungen als cloud-init-Dateien (`user-data`, `network-config`) auf die Partition `bootfs`. Dort habe ich nachgesehen, ob Hostname, Schlüssel und WLAN-Land wirklich drinstehen. Ohne Bildschirm hätte ich einen Fehler sonst nicht bemerkt.
4. **Pi starten und finden:** Karte rein, Strom an, ca. 4 Minuten warten. `ping brain-pi.local` findet den Pi über seinen Namen, ohne dass ich die IP-Adresse kennen muss.
5. **Per SSH anmelden:** `ssh <benutzer>@brain-pi.local`. Beim ersten Mal den Fingerabdruck des Pi mit `yes` bestätigen, dann die Passphrase meines Schlüssels eingeben.
6. **Prüfen:**
   - `cloud-init status` → `done`: Die Einrichtung beim ersten Start ist fertig.
   - `uname -m` → `aarch64`: Das System läuft in 64 Bit.
   - `free -h`: Arbeitsspeicher und Swap.
   - `vcgencmd measure_temp`: Temperatur im passiven Gehäuse.
7. **Aktualisieren:** `sudo apt update` lädt nur die aktuelle Liste der verfügbaren Paketversionen und installiert nichts. `sudo apt full-upgrade -y` installiert danach die neueren Versionen und darf dafür auch Pakete ersetzen oder entfernen. Bei mir gab es nichts zu aktualisieren, und ein Neustart war nicht nötig (`/var/run/reboot-required` fehlte).

**Messwerte nach dem ersten Start:**

| Wert | Ergebnis |
|---|---|
| RAM gesamt / belegt / verfügbar | 3,7 GiB / 189 MiB / 3,5 GiB |
| Swap | 2,0 GiB, leer |
| Temperatur im Leerlauf | 48,7 °C |
| System | Raspberry Pi OS Lite 64-bit auf Basis von Debian 13 „Trixie“ |

### Phase 2: Updates und Absicherung (05.12.2026)
1. **Ist-Zustand prüfen:** `sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication)'` zeigt die SSH-Einstellungen, die wirklich gelten. Der Login per Passwort war schon aus, das hat der Imager in `/etc/ssh/sshd_config.d/50-cloud-init.conf` eingestellt. root durfte sich aber mit Schlüssel anmelden (`permitrootlogin without-password`).
2. **SSH härten** mit einer eigenen Datei `/etc/ssh/sshd_config.d/10-hardening.conf`:
   ```
   PermitRootLogin no
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   ```
   - Den Benutzer root gibt es auf jedem Linux-System, deshalb probieren Angreifer diesen Namen zuerst. Mit `no` ist diese Tür ganz zu, auch falls bei root irgendwann ein Schlüssel landet. Ich melde mich mit meinem eigenen Benutzer an und hole mir Admin-Rechte nur bei Bedarf mit `sudo`.
   - Die anderen beiden Zeilen stehen schon in der Datei vom Imager. So stehen trotzdem alle meine Regeln an einem Ort.
   - `10-`, weil sshd die Dateien alphabetisch liest und beim ersten gefundenen Wert bleibt. 10 kommt vor 50, also gewinnt meine Datei.
   - `sudo sshd -t` prüft die Konfiguration auf Fehler, `sudo systemctl reload ssh` lädt sie neu. Danach habe ich den Login in einem zweiten Fenster getestet und das erste erst dann geschlossen. Ohne Bildschirm am Pi hätte ich mich sonst aussperren können.
3. **Firewall (ufw):**
   - `sudo apt install ufw -y` installiert sie. Nach der Installation ist sie noch aus.
   - `sudo ufw allow 22/tcp` erlaubt SSH, bevor die Firewall angeht, sonst sperre ich mich aus.
   - `sudo ufw enable` schaltet sie ein, auch nach jedem Neustart.
   - `sudo ufw status verbose` zeigt: Eingehend ist alles zu außer Port 22, ausgehend ist alles offen.
   - Die Firewall ist wie die Wände eines Hauses: Alle Türen sind zu, nur die Haustür an Port 22 nicht. Die geht nur mit meinem SSH-Schlüssel auf.
4. **Automatische Updates (unattended-upgrades):**
   - `sudo apt install unattended-upgrades -y`, dann `sudo dpkg-reconfigure -plow unattended-upgrades` und mit „Yes“ einschalten.
   - `cat /etc/apt/apt.conf.d/20auto-upgrades` zeigt zwei Einsen: Die Paketliste wird täglich geholt, und die Updates werden täglich installiert. `systemctl list-timers 'apt-daily*'` zeigt die beiden Timer, die das auslösen.
   - Eigene Datei `/etc/apt/apt.conf.d/52unattended-upgrades-local`:
     ```
     Unattended-Upgrade::Automatic-Reboot "true";
     Unattended-Upgrade::Automatic-Reboot-Time "03:00";
     Unattended-Upgrade::Origins-Pattern {
             "origin=Raspberry Pi Foundation,codename=${distro_codename},label=Raspberry Pi Foundation";
     };
     ```
   - Neu gestartet wird nur, wenn ein Update es verlangt, und dann um 3 Uhr. Dazu kommen Kernel und Firmware aus dem Raspberry-Pi-Archiv, sonst gäbe es automatisch nur Debian-Pakete.
   - `52`, weil apt es andersherum macht als sshd: Hier gilt der zuletzt gelesene Wert. 52 kommt nach 50, also gewinnt wieder meine Datei.
   - Geprüft mit `apt-config dump | grep -i automatic-reboot` und dem Probelauf `sudo unattended-upgrade --dry-run --debug`, der alle erlaubten Quellen anzeigt.
5. **Swap prüfen:** `swapon --show` zeigt `/dev/zram0` mit 2 GiB. Das ist zram: Selten genutzte Daten werden komprimiert im RAM abgelegt statt auf der langsamen microSD. Das hatte das System schon selbst eingerichtet.

Noch offen: WLAN abschalten, sobald das LAN-Kabel da ist.

### Phase 3: Tailscale (05.12.2026)
Tailscale verbindet meine Geräte zu einem privaten, verschlüsselten Netz, dem Tailnet. Jedes Gerät bekommt eine feste Adresse `100.x.y.z` und einen Namen. So komme ich von überall an den Pi, ohne dass er aus dem Internet erreichbar ist.

1. **Konto anlegen** auf tailscale.com, über ein bestehendes Konto mit Zwei-Faktor-Anmeldung. Wer in dieses Konto kommt, kommt auch in mein Tailnet.
2. **PC:** `winget install --id Tailscale.Tailscale`, dann über das Symbol in der Taskleiste anmelden. `tailscale status` zeigt den PC mit seiner 100er-Adresse.
3. **Pi: Paketquelle einrichten und installieren.** Statt das Installationsskript ungesehen auszuführen (`curl … | sh`), habe ich die Schritte einzeln gemacht:
   ```
   curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg > /dev/null
   curl -fsSL https://pkgs.tailscale.com/stable/debian/trixie.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list
   sudo apt update
   sudo apt install tailscale -y
   ```
   - Die erste Datei ist der öffentliche Signaturschlüssel von Tailscale. Tailscale unterschreibt seine Pakete, und apt prüft mit diesem Schlüssel jede Unterschrift. Ein gefälschtes Paket würde apt ablehnen.
   - Die zweite Datei sagt apt, woher es Tailscale holt. Mit `signed-by` gelten nur Pakete, die mit genau diesem Schlüssel unterschrieben sind.
4. **Pi anmelden:** `sudo tailscale up` zeigt einen Link, den ich am PC im Browser geöffnet und bestätigt habe. So landet kein Passwort auf dem Pi.
5. **Schlüsselablauf für den Pi abschalten** (Admin-Konsole → Gerät → Disable key expiry): Der Pi läuft dauerhaft. Liefe sein Schlüssel ab, während ich unterwegs bin, wäre er aus dem Tailnet raus, und neu anmelden könnte ich ihn nur zu Hause. Beim PC bleibt der Ablauf an. An dem sitze ich und kann mich jederzeit neu anmelden.
6. **Tailscale automatisch aktualisieren:** `sudo tailscale set --auto-update`. unattended-upgrades aktualisiert nur Pakete von Debian und Raspberry Pi, Tailscale kommt aus einer eigenen Quelle.
7. **Testen:**
   - `tailscale ping brain-pi` vom PC: Die Antwort kommt direkt über das Heimnetz.
   - `ssh <benutzer>@brain-pi` vom PC, dann auf dem Pi `echo $SSH_CONNECTION`: Die Verbindung kommt von der 100er-Adresse des PCs, läuft also durch Tailscale.
   - Von unterwegs: iPhone mit der Tailscale-App nur im Mobilfunk (WLAN aus), dann auf dem Pi `tailscale ping <iPhone>`. Der Pi bekommt eine Antwort.

An der Firewall musste ich nichts ändern. Tailscale baut seine Verbindungen von innen nach außen auf, und SSH läuft weiter über Port 22.

`brain-pi.local` funktioniert nur zu Hause, `brain-pi` überall im Tailnet.

### Phase 4: Vault-Sync mit Syncthing (05.–06.12.2026)
Claude Code auf dem Pi braucht eine eigene Kopie meines Obsidian-Vaults. Syncthing gleicht den Vault-Ordner zwischen PC und Pi ab, in beide Richtungen und innerhalb von Sekunden. Die beiden Geräte reden direkt miteinander durch den Tailscale-Tunnel.

1. **Syncthing auf dem Pi** aus der offiziellen Paketquelle, wie bei Tailscale mit Signaturschlüssel:
   ```
   sudo mkdir -p /etc/apt/keyrings
   sudo curl -L -o /etc/apt/keyrings/syncthing-archive-keyring.gpg https://syncthing.net/release-key.gpg
   echo "deb [signed-by=/etc/apt/keyrings/syncthing-archive-keyring.gpg] https://apt.syncthing.net/ syncthing stable-v2" | sudo tee /etc/apt/sources.list.d/syncthing.list
   sudo apt update
   sudo apt install syncthing -y
   sudo systemctl enable --now syncthing@<benutzer>.service
   ```
   `@<benutzer>` startet Syncthing als mein Benutzer und nicht als root. So gehören mir die Vault-Dateien.
2. **Automatische Updates:** Diese Version aktualisiert sich nicht selbst. In `52unattended-upgrades-local` steht deshalb zusätzlich `"origin=Syncthing,label=Syncthing";`. `${distro_codename}` geht hier nicht, weil der Codename bei Syncthing `debian` heißt und nicht `trixie`.
3. **Firewall:** `sudo ufw allow in on tailscale0 to any port 22000 proto tcp`, dasselbe noch einmal mit `udp`. Syncthing ist so nur durch den Tailscale-Tunnel erreichbar, aus dem WLAN nicht.
4. **Weboberfläche des Pi über einen SSH-Tunnel:** am PC `ssh -N -L 8385:127.0.0.1:8384 <benutzer>@brain-pi`, dann im Browser `http://127.0.0.1:8385`.
   - In der Oberfläche lässt sich alles einstellen, auch mit welchen Geräten mein Vault geteilt wird. Deshalb lauscht sie nur auf `127.0.0.1`, ist also nur vom Pi selbst aus erreichbar.
   - Der SSH-Tunnel leitet Port 8385 auf meinem PC verschlüsselt an diese Adresse auf dem Pi weiter. An die Oberfläche kommt damit nur, wer meinen SSH-Schlüssel hat. `-N` heißt: nur der Tunnel, keine Befehlszeile.
5. **Syncthing auf dem PC:** `winget install --id BillStewart.SyncthingWindowsSetup --interactive`, für meinen Benutzer. Es startet bei jeder Anmeldung.
6. **Keine fremden Server:** Auf beiden Geräten sind NAT traversal, Global Discovery, Local Discovery und Relaying aus. Stattdessen hat jedes Gerät die feste Tailscale-Adresse des anderen eingetragen (`tcp://<Tailscale-IP>:22000`). Gekoppelt sind die Geräte über ihre Geräte-ID, das ist der Fingerabdruck ihres Schlüssels.
7. **Ausnahmen in der `.stignore`.** Die liegt auf beiden Geräten, weil sie selbst nicht synchronisiert wird:
   ```
   /.git
   /.obsidian/workspace.json
   /.obsidian/workspace-mobile.json
   /.obsidian/cache
   /.obsidian/plugins/obsidian-local-rest-api/data.json
   /.trash
   ```
   - `.git` ist das Git-Backup, das Obsidian auf dem PC alle 10 Minuten anlegt. Würden zwei Rechner gleichzeitig in dieselbe Git-Datenbank schreiben und Syncthing die halbfertigen Dateien hin- und herkopieren, ginge sie kaputt. Auf dem Pi brauche ich sie auch nicht.
   - Fensterzustand und Cache von Obsidian ändern sich ständig und gelten nur für ein Gerät.
   - Der API-Schlüssel des Obsidian-Plugins Local REST API gilt nur für den PC.
8. **Ordner teilen:** am PC mit einfacher Dateiversionierung (5 Versionen), am Pi unter `~/Vault` angenommen. In Syncthing 2.1 lassen sich Ignoriermuster erst nach dem Anlegen bearbeiten. Mit dem Haken „Ignoriermuster hinzufügen“ startet der Ordner pausiert, bis sie gespeichert sind.
9. **Testen:**
   - Pi → PC: `echo "Test vom Pi: $(date)" > ~/Vault/Sync-Test.md`, die Notiz war nach wenigen Sekunden in Obsidian.
   - PC → Pi: eine Zeile in Obsidian ergänzt, `cat ~/Vault/Sync-Test.md` auf dem Pi zeigte sie.
   - Löschen: `rm ~/Vault/Sync-Test.md` auf dem Pi. Die Notiz verschwand auch am PC, aber eine Kopie lag in `.stversions`.

**Wenn Claude auf dem Pi eine Notiz löscht oder zerschießt,** hebt der PC die alte Fassung in `.stversions` auf, bevor er die Änderung übernimmt. Zusätzlich steht sie im Git-Backup am PC.

**RAM** mit Tailscale und Syncthing: 283 MiB belegt (nach Phase 1: 189 MiB), 3,4 GiB verfügbar, Swap leer.

### Phase 5: Claude Code mit Remote Control als systemd-Dienst (06.12.2026)
1. **Claude Code installieren** über die apt-Quelle von Anthropic (Kanal `stable`, arm64). Die Herkunft `o=Anthropic,l=Anthropic` habe ich in die Datei `52unattended-upgrades-local` eingetragen, damit Claude Code nachts automatisch aktualisiert wird.
2. **Anmelden** mit `claude auth login` (Pro-Abo): Den angezeigten Link am PC öffnen und den Code zurück in den Pi einfügen.
3. **`sudo` absichern:** Mit `visudo` die Datei `/etc/sudoers.d/90-sudo-pro-terminal` mit `Defaults timestamp_type=tty` angelegt. Test in einem zweiten Fenster: `sudo -n true` meldet „a password is required“. Warum, steht unter Probleme & Lösungen.
4. **Dienst anlegen:** `/etc/systemd/system/claude-remote.service` mit `User=julian`, `WorkingDirectory=/home/julian/Vault`, `ExecStart=… claude remote-control --name brain-pi --capacity 10`, `Restart=always` und `RestartSec=30`. Der Dienst startet Claude Code beim Hochfahren und nach jedem Absturz neu, auch ohne offenes Terminal. Der allererste Start (dem Ordner vertrauen, Remote Control einschalten) musste einmal von Hand laufen.
5. **Persönlichen Kontext einrichten:** `~/.claude/CLAUDE.md` mit Infos über mich und Regeln für den Vault, dazu die Plugins ponytail, obsidian und watch sowie git, ffmpeg und yt-dlp.
6. **Testen:**
   - vom iPhone `free -h` ausgeführt
   - eine Datei vom Handy aus angelegt (mit Bestätigung am Handy), sie kam per Syncthing am PC an
   - den Pi neu gestartet, Claude Code hat sich von selbst wieder verbunden
   - vom Handy gefragt, was am Montag ansteht: Claude hat Trainingsplan und Aufgaben selbst im Vault gefunden

**Was darf Claude auf dem Pi?** Claude Code läuft als mein Benutzer und arbeitet im Vault. Lesen und Notizen im Vault bearbeiten darf er ohne Nachfrage. Alles andere, zum Beispiel Programme installieren oder Befehle, die etwas außerhalb des Vaults ändern, muss ich am Handy bestätigen. `sudo` geht nur mit meinem Passwort im jeweiligen Terminal.

### Phase 6: Umzug auf die SSD und Backups (bewusst weggelassen)
Bewusst weggelassen, weil die microSD-Karte bisher keine Probleme macht. Auch sonst lief der Pi bisher ohne Probleme. Falls doch, habe ich diese Anleitung und setze ihn damit neu auf. Was ich dann ändere, ergänze ich hier.

## Probleme & Lösungen
### Passphrase falsch abgeschrieben (Phase 1)
- **Was passiert ist:** Bei `ssh` kam nach der Eingabe zweimal wieder `Enter passphrase for key …`. Bei `sudo` ging das Passwort erst beim dritten Mal (`Sorry, try again`).
- **Ursache:** Ich hatte die Passphrase falsch aus meinem Notizbuch abgeschrieben. Dazu kommt, dass ich zwei Passwörter habe, die man leicht durcheinanderbringt: die Passphrase meines SSH-Schlüssels auf dem PC und das Passwort meines Benutzers auf dem Pi für `sudo`.
- **Lösung:** Ich habe die Passphrase ohne den Pi getestet. `ssh-keygen -y -f $env:USERPROFILE\.ssh\id_ed25519` zeigt bei richtiger Passphrase den öffentlichen Schlüssel an. So wusste ich, dass es an der Passphrase lag und nicht am Pi. Den Befehl hat mir Claude gezeigt.
- **Nächstes Mal:** Beide Passwörter im Notizbuch eindeutig beschriften.

### `sudo` galt für alle Fenster (Phase 5)
- **Was passiert ist:** Beim Absichern für Claude Code fiel auf, dass `sudo` mit `timestamp_type=global` eingestellt war.
- **Ursache:** Mit dieser Einstellung gilt ein einmal eingegebenes `sudo`-Passwort 15 Minuten lang für alle Programme meines Benutzers, nicht nur für das Terminal, in dem ich es eingegeben habe. Damit hätte auch der Claude-Dienst in dieser Zeit ohne Passwort root werden können.
- **Lösung:** `Defaults timestamp_type=tty` in einer eigenen Datei unter `/etc/sudoers.d/`, angelegt mit `visudo`. Jetzt gilt das Passwort nur im eigenen Terminal. Geprüft mit `sudo -n true` in einem zweiten Fenster.
- **Nächstes Mal:** Bevor ein Programm mit meinem Benutzer dauerhaft läuft, prüfen, was dieser Benutzer alles darf.

## Fazit
- **Ziel erreicht:** Der Pi läuft seit dem 05.12.2026 rund um die Uhr, ohne Absturz.
- **Token:** Der Pi spart keine Token. Verbraucht wird bei Anthropic, egal wo Claude Code läuft. Aber Claude ist für mich wesentlich hilfreicher geworden: Vom Handy und vom iPad in der Uni greift er direkt auf meinen Obsidian-Vault zu, kennt meine Notizen und Pläne und trägt Ergebnisse selbst ein.
- **Gelernt:** per SSH mit Schlüsseln arbeiten, Programme als systemd-Dienste laufen lassen, einen Server absichern (Firewall, automatische Updates, `sudo`), Tailscale und Syncthing einrichten.
- **Bewusst offen:**
  - ein eigener Linux-Benutzer nur für Claude, ohne `sudo` und nur mit Zugriff auf den Vault
  - ein LAN-Kabel, falls das WLAN irgendwann nicht mehr stabil läuft
  - Phase 6 (SSD und Backups), siehe oben

## Wie dieses Projekt entsteht
Ich baue den Server selbst auf und nutze Claude (KI-Assistent von Anthropic) dabei als Lernhilfe.

**Claude** hat meine Fragen beantwortet, die Schritte grob vorgegeben und erklärt, das Gerüst für dieses README vorgeschlagen und meine Texte geprüft. Die Preisangaben hat Claude mit Quellen belegt und umformuliert, die Stromtabelle aus Schätzwerten berechnet.

**Von mir** sind der Text zu Ziel und Hardware und alle Entscheidungen. Am Pi tippe ich alle Befehle selbst und nehme alle Einstellungen selbst vor. Fehler suche ich zuerst selbst. Komme ich an einer schweren Stelle nicht weiter, hilft mir Claude, und das steht dann beim jeweiligen Problem unter „Probleme & Lösungen“.

**Meine Regel:** Ich übernehme nichts, das ich mir nicht selbst erklären oder herleiten kann. Ich arbeite so, dass ich den Server danach auch ohne KI nachbauen könnte.
