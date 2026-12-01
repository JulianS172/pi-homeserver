# pi-homeserver

Ein Raspberry Pi 4 als Homeserver, über den ich Claude Code mit meinem Obsidian-Vault jederzeit und von überall per Remote Control nutze.

**Stand:** in Arbeit, Phase 1 von 7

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
| Netzwerk | LAN-Kabel direkt am Router (geplant) |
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

Rechnung: Leistung × 8760 h ÷ 1000 = kWh pro Jahr, mal Strompreis. Die Leistungswerte sind Schätzungen. Nachmessen mit einem Strommessgerät steht noch aus.

### Grenzen
- **RAM:** 4 GB sind genau das Minimum. Mehrere Claude-Sessions gleichzeitig werden eng.
- **Speicher:** Die microSD ist langsam und verschleißt im Dauerbetrieb. Vor dem Dauerbetrieb ziehe ich auf eine SSD um.
- **Kühlung:** Im passiven Gehäuse kann der Pi heiß werden. Ab etwa 80 °C taktet er herunter.
- **Plattform:** Der Pi läuft mit Linux auf ARM. Windows-spezifische Programme wie meinen GameFocus kann Claude dort bearbeiten, aber nicht testen.

### Woran ich merke, dass er nicht mehr reicht
- `free -h` zeigt in der Spalte `available` dauerhaft fast 0, und der Swap wächst weiter.
- Im Systemprotokoll (`journalctl`) stehen Abstürze wegen Speichermangel (OOM).
- `vcgencmd get_throttled` meldet Drosselung, obwohl die Kühlung verbessert ist.

Wenn das bleibt, obwohl ich das Setup angepasst habe (zram, nur eine Session gleichzeitig), steige ich auf einen gebrauchten Mini-PC mit 16 GB um.

## Architektur
<!-- Nach Phase 5: Welche Teile laufen wo, und wie reden sie miteinander? Am besten mit Diagramm. -->

## Entscheidungen
<!-- Pro Entscheidung: Was stand zur Wahl, was hast du genommen, und warum? -->

## Setup-Schritte
- [ ] Phase 1: System installieren und per SSH verbinden
- [ ] Phase 2: Updates und Absicherung
- [ ] Phase 3: Tailscale
- [ ] Phase 4: Vault-Sync
- [ ] Phase 5: Claude Code mit Remote Control als systemd-Dienst
- [ ] Phase 6: Umzug auf die SSD und Backups
- [ ] Phase 7: Doku fertigstellen

<!-- Pro Phase: die Befehle, und zu jedem in einem Satz, was er macht und warum. -->

## Probleme & Lösungen
<!-- Sofort mitschreiben, wenn etwas schiefgeht:
- Was ist passiert? Fehlermeldung wörtlich.
- Was war die Ursache?
- Wie hast du es gelöst, und was machst du nächstes Mal anders?
-->

## Wie dieses Projekt entsteht
Ich baue den Server selbst auf und nutze Claude (KI-Assistent von Anthropic) dabei als Lernhilfe.

**Claude** hat meine Fragen beantwortet, die Schritte grob vorgegeben und erklärt, das Gerüst für dieses README vorgeschlagen und meine Texte geprüft. Die Preisangaben hat Claude mit Quellen belegt und umformuliert, die Stromtabelle aus Schätzwerten berechnet.

**Von mir** sind der Text zu Ziel und Hardware und alle Entscheidungen. Am Pi tippe ich alle Befehle selbst und nehme alle Einstellungen selbst vor. Fehler suche ich zuerst selbst. Komme ich an einer schweren Stelle nicht weiter, hilft mir Claude, und das steht dann beim jeweiligen Problem unter „Probleme & Lösungen“.

**Meine Regel:** Ich übernehme nichts, das ich mir nicht selbst erklären oder herleiten kann. Ich arbeite so, dass ich den Server danach auch ohne KI nachbauen könnte.
