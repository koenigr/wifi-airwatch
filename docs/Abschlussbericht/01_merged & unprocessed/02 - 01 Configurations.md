# Gesamtdokumentation: Schulnetzwerk-Konfiguration, AP-Architektur & Fehleranalyse

> **GitHub / Privacy-Hinweis:** Dieses Dokument bündelt alle verifizierten Konfigurationsdaten, Netzwerkparameter, Hardware-Spezifikationen und Log-Analysen aus dem Schulnetzwerk-Projekt. Sensible Gerätekennungen (Seriennummern, konkrete Client-MAC-Adressen) wurden für die sichere Veröffentlichung auf GitHub anonymisiert bzw. durch Platzhalter ersetzt.

---

## 1. Physisches Netz, Topologie & Hardware-Architektur

### A. Netzwerktopologie & Kernkomponenten
* **Core-Switch:** Netgear 5300 ID6 (Layer-3-Switch / Zentrale Trunking-Instanz)
* **Access-Switches:** 
  * Netgear 4300 (z. B. Switch 2 für Hypervisor-Anbindung)
  * UW1 Pro24 PoE (Access-Switch für AirServer-Einheiten)
* **Internet-Uplink:** Link Aggregation Group (LAG) Trunk-Verbindung vom Core-Switch zum Hauptrouter (MainRouter)
* **Firewall & Virtualisierung:** VMWare ESXi Hypervisor über Netgear 4300 Switch 2 per VLAN-Trunk an den Netgear 5300 ID6 angebunden (betreibt u. a. die pfSense-Firewall)
* **WLAN-Infrastruktur:** Netgear WAC720 Access Points (Firmware 6.5.5.24), zentral gesteuert über den Netgear Wireless Controller (WNC, IP-Bereich `10.80.35.x`)

### B. Physischer AirPlay-Streaming-Pfad
```
[Schüler-/Lehrer-iPad] 
        │ (WLAN 5 GHz / VAP 10)
        ▼
[Netgear WAC720 AP] 
        │ (Trunk Port / Management VLAN 100 & Client VLAN 160)
        ▼
[UW1 Pro24 PoE Switch] ──► [AirServer 12 Empfänger]
        │
        ▼
[Netgear 5300 ID6 Core-Switch] 
        │ (VLAN Trunk)
        ▼
[Netgear 4300 Switch 2] 
        │
        ▼
[ESXi Hypervisor / pfSense Firewall (Pädagogisches Routing / Avahi Reflector)]
```

---

## 2. Netzweite VLAN-Struktur & IP-Subnetz-Zuordnung

| VLAN ID | Name / Zweck | Subnetz (CIDR) | AP-Interfaces (2.4 GHz / 5 GHz) | Authentifizierung & Funktionen |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 20** | FCS-Verwaltung | *Intern / Admin* | `ng7` (2.4G) / `ng8` (5G) | WPA2 PSK, administrative Verwaltung |
| **VLAN 60** | GMT-Pruefung | *Intern / Prüfungen* | `ng6` (2.4G) / `ng13` (5G) | WPA2 PSK, isoliertes Prüfungs-WLAN |
| **VLAN 100** | Management / FCS-Mgmt | `10.80.32.0/19` | `nms` / `eth0` / `ng3` / `ng12` | Management-Netz, AP IP: `10.80.34.77`, WNC: `10.80.35.24`, GW: `10.80.32.254` |
| **VLAN 110** | FCS-Gast / NG | *Intern / Gäste* | `ng5` (2.4G) / `ng11` & `ng15` (5G) | WPA2 PSK, Gastzugang |
| **VLAN 111** | FCS-OS / FCS-GMT_5 | *Intern / Oberstufe* | `ng4` (2.4G) / `ng9` & `ng14` (5G) | WPA2 Enterprise (802.1x RADIUS), **Captive Portal aktiv** (`ng4` & `ng14`) |
| **VLAN 150** | PAED_FCS / FCS-paed | *Intern / Pädagogik* | `ng0` (2.4G) / `ng1` (5G) | WPA2 PSK, Pädagogisches Netzwerk |
| **VLAN 160** | iPads (Schüler & Lehrer) | `172.23.0.0/23` | `ng2` (2.4G) / `ng10` (5G) | WPA2 PSK, Hauptnetz für mobile Endgeräte & AirPlay-Streaming |

---

## 3. Netgear WAC720 Access Point Hardware- & Systemdaten

* **Geräte-Identifikation:** Netgear `WAC720` (Product ID `3015`), Hardware-Version `1.2`
* **Seriennummer:** `[NETGEAR-SERIAL-REDACTED]` *(auf Original-Gerät: 4D7573EY006A6)*
* **Firmware & Bootloader:** Firmware-Version `6.5.5.24`, Boot-Version `1.0.0`, GIT Commit `gc3f1d80`
* **WLAN-Chipset & Architektur:** Broadcom BCM4352 (`chip 4352 rev 3`, `corerev 42`, Treiber-Version `1073.567`). Reine Broadcom-Architektur (keine Atheros-Komponenten vorhanden).
* **Anonymisierte Hardware MAC-Adressen:**
  * Physical Ethernet (`eth0`): `9C:3D:CF:XX:XX:08`
  * Management Interface (`nms`): `9C:3D:CF:XX:XX:00`
  * Radio 0 (2.4 GHz HW-MAC): `00:90:4C:XX:XX:66`
  * Radio 1 (5 GHz HW-MAC): `44:39:C4:XX:XX:03`
* **Systemkapazität & Regional-Code:** 2 physische Funkmodule (Radios), Hardware-Unterstützung für max. 16 VAPs (8 je Frequenzband), Ländercode `276` (Deutschland / DE).

---

## 4. Funkfrequenz- & Radio-Spezifikationen

### Radio 0 (2.4 GHz - Broadcom `wifi0`)
* **Betriebsmodus:** 802.11b/g/n (Mode 13)
* **Aktiver Kanal & Kanalbreite:** Kanal 11 (`chanspec 11`, 20 MHz Kanalbreite) *(Im Praxisbetrieb weitgehend deaktiviert/minimiert)*
* **Interfaces & BSSID-Bereich:** `ng0` bis `ng7` + `wifi0` (BSSID-Bereich: `9c:3d:cf:xx:xx:00` bis `07`)
* **Funkparameter:** Beacon-Intervall 320 ms, DTIM-Intervall 3, Multicast-Rate-Limit 50 pps

### Radio 1 (5 GHz - Broadcom `wifi1`)
* **Betriebsmodus:** 802.11a/n/ac (Mode 21)
* **Aktiver Kanal & Kanalbreite:** Kanal 52 mit 80 MHz Kanalbreite (`chanspec 52/80` - VHT80) *(Hauptband für iPads)*
* **Interfaces & BSSID-Bereich:** `ng8` bis `ng15` + `wifi1` (BSSID-Bereich: `9c:3d:cf:xx:xx:10` bis `17`)
* **Funkparameter:** Beacon-Intervall 700 ms, DTIM-Intervall 3, Band Steering aktiv (`Withhold count: 1`), Multicast-Rate-Limit 300 pps

---

## 5. Vollständige 16-VAP (Virtual Access Point) Matrix

| VAP Index | Linux Interface | SSID Name | VLAN | Auth-Typ / Verschlüsselung | Captive Portal Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VAP 0** | `ng0` | `PAED_FCS / PAED_FCS24` | 150 | WPA2 PSK | Inaktiv (0) |
| **VAP 1** | `ng1` | `FCS-paed` | 150 | WPA2 PSK | Inaktiv (0) |
| **VAP 2** | `ng2` | `iPads / iPads24` | 160 | WPA2 PSK | Inaktiv (0) |
| **VAP 3** | `ng3` | `FCS-Management / FCS-Mgmt24` | 100 | WPA2 PSK (MAC-Filter) | Inaktiv (0) |
| **VAP 4** | `ng4` | `FCS-OS / FCS-OS_24` | 111 | WPA2 Enterprise (802.1x RADIUS) | **Aktiv (1)** |
| **VAP 5** | `ng5` | `FCS-Gast / FCS-Gast24` | 110 | WPA2 PSK (MAC-Filter) | Inaktiv (0) |
| **VAP 6** | `ng6` | `GMT-Pruefung / GMT-Pruefung24` | 60 | WPA2 PSK | Inaktiv (0) |
| **VAP 7** | `ng7` | `FCS-Verwaltung / FCS-Verwaltung24` | 20 | WPA2 PSK | Inaktiv (0) |
| **VAP 8** | `ng8` | `FCS-Verwaltung` (5 GHz) | 20 | WPA2 PSK | Inaktiv (0) |
| **VAP 9** | `ng9` | `FCS-GMT_5 / FCS-OS_5` | 111 | WPA2 Enterprise (RADIUS) | Inaktiv (0) |
| **VAP 10** | `ng10` | `iPads` (5 GHz) | 160 | WPA2 PSK | Inaktiv (0) |
| **VAP 11** | `ng11` | `NG` (5 GHz) | 110 | WPA2 PSK | Inaktiv (0) |
| **VAP 12** | `ng12` | `FCS-Management` (5 GHz) | 100 | WPA2 PSK | Inaktiv (0) |
| **VAP 13** | `ng13` | `GMT-Pruefung` (5 GHz) | 60 | WPA2 PSK | Inaktiv (0) |
| **VAP 14** | `ng14` | `FCS-OS_5` (5 GHz) | 111 | WPA2 Enterprise (RADIUS) | **Aktiv (1)** |
| **VAP 15** | `ng15` | `FCS-Gast` (5 GHz) | 110 | WPA2 PSK | Inaktiv (0) |

---

## 6. Captive Portal & Umleitungs-Mechanik

* **Service Daemon:** `captive_app` auf dem AP
* **Aktive Schnittstellen:** Nur auf `ng4` (2.4 GHz) und `ng14` (5 GHz) geschaltet
* **Ziel-Controller:** Netgear Wireless Controller (`10.80.35.24`), Port 6649 (Landing Page)
* **Verkehrs-Umleitung:** `iptables MASQUERADE`-Regeln leiten unauthentifizierten HTTP-Traffic (Port 80) auf Port 6651 des Controllers um.

---

## 7. Client-Management, Roaming & L3-Mobilität

* **Client-Dichte:** Verarbeitet zeitgleich über 32 aktive Client-MAC-Adressen im RAM an einer einzelnen Station.
* **Fast Roaming (802.11r / FT):** Verarbeitung von `FT_MSG_ID_FOREIGN_CLIENT_ASSOCIATION`-Events zur nahtlosen Übergabe reisender Clients zwischen Nachbar-APs.
* **Layer-3 Roam Tunneling:** `Total Tunnel Count: 0` (Clients verbleiben direkt an ihrem Heimat-AP `10.80.34.77` verankert).
* **Fast Transition Bridge Table (`ftbr_cli`):** Bestätigt aktive Bridging-Einträge für iPads (VLAN 160) an `ng2` sowie Selbstregistrierung der Management-Schnittstelle `nms` -> `eth0` (VLAN 100).

---

## 8. Controller-Kopplung & Discovery-Protokolle

* **State Machine (7 Stufen):** `IDLE` ➔ `WNC_LINK_UP` ➔ `SSH_KEY` ➔ `FW_CHECK` ➔ `AUTH` ➔ `AUTH_ACK` ➔ `CFG_DNLD` ➔ `RUN`
* **SSH-Absicherung:** SSH-Public-Key (`ssh-rsa`) wird fragmentiert vom Controller übermittelt.
* **Discovery UDP-Ports:** Port `7890` (Standard Discovery), Port `7892` (Unicast Registration), Port `7893` (Multicast Registration)
* **Multicast-Routing:** Temporäre Route für `224.0.100.250` während der Controller-Ermittlung.

---

## 9. Low-Level Paketstatistiken, Treiber & Sicherheits-Daemons

* **Airtime Fairness:** Broadcom Kernel-Treiber (`wl0`/`wl1`) steuert Sendezeiten via `wlc_eatf_up`.
* **IPv6 Status:** `no IPv6 routers present` auf 5 GHz VAPs.
* **Sicherheits-Daemons:** Rogue AP Detection (`rapd`) überwacht Sendeumfeld durch Probe-Frame-Tracking (`RAPD_SET_PROBE_MACADDR`).
* **Frame- & Paket-Statistiken (`ftbr_cli_dbgstats.txt`):**
  * WLAN-Frames: `4.104.672`
  * Ethernet-Pakete: `15.099.585`
  * VLAN-Pakete: `3.714.659`
  * Probe Requests: `5.074.269`
  * Proxy-ARP-Anfragen: `3.392.913` verarbeitet
  * **Multicast Drops (Rate-Limit):** 54.052 verworfene Pakete auf 2.4 GHz vs. 434 Drops auf 5 GHz.

---

## 10. Funkumgebungs-Ereignisse des Controllers (`RF_Events_Logs.csv`)

* **Umfang:** 526 protokollierte Funk-Ereignisse über 26 Access Points hinweg.
* **2.4-GHz-Störungen:** 515 Major-Events mit der Meldung `Bad environment detected` (vor allem auf Kanal 1, 6 und 11).
* **5-GHz Radar-Erkennung (DFS):** Automatische Kanalwechsel (z. B. von Kanal 108/112 auf 52) nach Radar-Erkennung (`RADAR detect`).
* **Dynamische Sendeleistung:** Automatisierte Nachregelung der Sendeleistung (FULL, HALF, QUARTER) durch den Controller.

---

## 11. Ursachenanalyse: AirPlay-Abbrüche, Treiber-Instabilitäten & Daemon-IPC

### A. Hauptursache der AirPlay-Abbrüche: Instabiles Band-Steering (`rsl_app_750.txt`)
* **Massives Band-Bouncing (1.113 Reassoziierungen):** Das Log belegt **1.113 automatische Bandwechsel** von Schüler-iPads zwischen 2.4 GHz (`ng2`) und 5 GHz (`ng10`).
* **1.970+ DEAUTH-Events:** 885 REASSOCs auf `ng2`, 228 REASSOCs auf `ng10` sowie 1.974 DEAUTH-Events (`ng2`: 882, `ng10`: 1.092). Bei jedem Frequenzwechsel wird die AirPlay-UDP-Multicast-Session schlagartig abgebrochen.

### B. Hardware Sende-Puffer Lockups (`Block data_fifo`)
* **Minütliche Puffer-Sperren:** Über 4.200 Log-Zeilen dokumentieren Blockaden der Hardware-Sende-Puffer (`Block data_fifo is 0 for ifnum 0/1`).
* **5-Minuten-Lockup auf 5 GHz:** Eine 5-minütige Puffer-Sperre erzwingt einen automatischen Konfigurations-Reset (`RSL_CA_CONF_PUSH_NEEDED`).
* **TXQ Überlauf:** 5 GHz Sende-Warteschlangen überlastet (`qlength = 2008`).

### C. IPC-Fehler & DHCP-Option 43 (`log_mgr_548.txt`, `stats_mgr_1074.txt`, `ipcsendfail.txt`)
* **Stündliche IPC-Fehler:** `log_mgr` und `stats_mgr` protokollieren im exakten 45- bis 60-Minuten-Takt `ERR :log_mgr_proc_not : Not expecting msg 34 type notif`, getriggert durch DHCP-Re-Lease-Vorgänge (`FT_DHCPCD_NOTIFY`).
* **Socket-Fehler:** Fehlgeschlagene Socket-Übertragungen zwischen `ft_dhcpcd_notify` und `ft_br`.

### D. System-Startablauf (`sysmon_482.txt` & `version.txt`)
* **3-Stufen Bootup:** SysMon lädt Kernel-Module und Daemons geordnet in 3 Levels (`log_mgr` ➔ `apcfg_mgr` ➔ `rsl_app` ➔ `stats_mgr` ➔ `eapd`/`nas`).
* **Einsatzbereitschaft:** AP meldet nach 1 Minute und 4 Sekunden `[AP is UP]`.
* **Crash-Dumps:** Log-Archivierung in `applog.tar.gz` auf der `/ft_log`-Partition.
