# Features des yaVDR Webfrontend (Stand yaVDR 0.6.1)
## Dashboard

- VDR Status (= Upstart Job Status)
- aktuell konfiguriertes Frontend
- Xorg Auflösung
- Shutdown-Methode (S5, S3, nvram-Reboot + Shutdown)
- CPU load (average 1, 5, 15 Minuten)
- RAM-Belegung
- aktuell konfigurierte Soundkarte
- Liste der Timer
- Liste der Aufnahmen

## Einstellungen

### Allgemein

- Ausgabe (VDR-Plugin/KODI/headless)
- Lifeguard-Addon (An/Aus, vorkonfigurierte Shutdown-Hindernisse)
- EPG Charset Override

### Kanäle

Kanal-Editor mir Channelpedia Anbindung

## Fernbedienung

### Lirc-Konfiguration

- Lirc (An/Aus)
- Vorkonfigurierte Profile für Empfänger
- Serielle Schnittstelle für Homebrew-Geräte

### Sundtek-IR Empfänger

- An/Aus
- für Ältere Sticks mit Software-Decoder: IR-Profil (neuere Sticks nur NEC)

### Xorg-Konfiguration

- Dual Head Betrieb (An/Aus)
- Graphtft auf dem zweifen Monitor (An/Aus)
- Primärer/Sekundärer Monitor
  - Auflösung
  - Refresh-Rate
  - Overscan
- Bildschirme neu erkennen
- Deinterlacing-Einstellungen für die VDR-Frontends

## Sundtek

- Netzwerkfreigabe aktivieren
- Empfangswege für einzelne Sticks festlegen

### System

- WFE Sprachauswahl
- Shudown-Methode (S5, S3, nvram-Reboot)
- Aufweck-Methode (API, nvram)
- Grub-Timeout

### Netzwerk

- WOL-Einträge für Rechner im Netzwerk
- Statisch konfigurierte Freigbaen für den avahi-mounter

## Pakete

- apt-get update
- apt-get clean
- Pakete (de-)installieren
- VDR-Plugins (de-)aktivieren

### Konfigurationsdateien direkt bearbeiten

wie z.B. lircd.conf

## System

### Aktionen

- Bildschirme wechseln
- Rechner neu starten
- KODI killen
- KODI Konfiguration löschen
- VDR neu starten

### Befehle

Verschiedenen Ausgaben von CLI-Tools:

- top
- ifconfig
- df -h
- dmesg
- ls /dev/dvb/

### Logdateien

- syslog
- tntnet
- KODI (aktuelles und letztes)

### Konfigurationsdateien (statisch einsehbar)

#### Lirc

- lircd.conf
- hardware.conf

#### VDR

- setup.conf
- remote.conf

#### Xorg

- /etc/X11/xorg.conf.yavdr
- /var/log/Xorg.0

#### Alsa

* aplay -l
* asound.conf

#### Pakete

- installierte Pakete
- apt-history

#### yaVDR Datenbank

