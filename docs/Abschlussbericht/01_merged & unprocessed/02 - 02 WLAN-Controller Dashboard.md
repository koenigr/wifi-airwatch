# 02.02 WLAN-Controller Dashboard: Qualitätskriterien, Leerlauf-Anomalien & Lastanalysen

Die systematische Überwachung und Analyse von Drahtlosnetzwerken in Bildungseinrichtungen beruht in der Praxis maßgeblich auf den zentralen Dashboards der eingesetzten Wireless LAN Controller. Im Rahmen der Untersuchung der Schulnetzwerk-Infrastruktur wurden die Dashboard-Metriken des zentralen Netgear Wireless Controllers (WC7600V2) sowie der angrenzenden UniFi-Controller-Umgebung detailliert evaluiert. Dabei zeigte sich ein zentrales methodisches Spannungsfeld: Automatisch generierte Qualitätswarnungen des Dashboards korrelieren im realen Schulbetrieb häufig nicht direkt mit wahrnehmbaren Beeinträchtigungen der Endanwender, während gravierende strukturelle Auslastungen im Leerlauf durch mathematische Artefakte maskiert oder verzerrt werden.

---

## 1. Schwellenwerte & Qualitätskriterien der AP-Bewertung

Zur automatisierten Identifikation auffälliger Access Points definiert das Controller-Dashboard ein dreistufiges Regelwerk. Ein Access Point bzw. eine Funkzelle wird im System als **„Bad“ (Auffällig)** eingestuft, sobald einer oder mehrere der folgenden Schwellenwerte überschritten werden:

* **Sendewiederholungen (Tx Retries):** $> 30\,\%$ aller gesendeten Frames.
* **Durchschnittliche Signalstärke (Avg. Signal):** Swächer als $-60 \text{ dBm}$ am Client/AP.
* **Durchschnittliche Funkstörung (Avg. Interference):** $> 20\,\%$ Kanalbelegung durch Fremdsignale oder Rauschen.

### Parameter-Matrix der Dashboard-Kritikalität

| Qualitätsmetrik | Definierter Schwellenwert | Auslöser für Status „Bad“ | Mess-Schnittstelle / Quelle |
| :--- | :--- | :--- | :--- |
| **Tx Retries** | $> 30\,\%$ | Erhöhte Bildratendrosselung, Rahmenverluste im Medium | Broadcom/Atheros Treiber-Counter |
| **Avg. Signal (RSSI)** | $< -60	ext{ dBm}$ (z.B. $-65 \text{ bis } -75 \text{ dBm}$) | Zellrand-Problematik, Sticky Clients, Asymmetrie | Beacon- & Probe-Response-Analyse |
| **Avg. Interference** | $> 20\,\%$ | Co-Channel Interference (CCI), Fremd-SSIDs, Mikrowellen | RF Spectrum Analysis / AP Radio Monitor |

Diese Schwellenwerte dienen dem Administrator als primäres Frühwarnsystem, um Funklöcher, Überlappungen und Störquellen im Gebäude ohne manuelle Ausleuchtung zu erkennen.

---

## 2. Das Leerlauf-Paradoxon: Verzerrung von Retry-Statistiken ohne Client-Last

Bei der praktischen Überprüfung der Räume und dem Abgleich mit den Dashboard-Daten trat ein auffälliges Phänomen zu Tage: In vollständig leeren Klassenzimmern meldete das Dashboard für bestimmte Access Points extrem hohe Sendewiederholungsraten von **über 30 % Tx Retries**, während die tatsächliche AirTime-Auslastung der Funkzelle bei verschwindend geringen **0,3 %** lag.

```
[Leerlaufbetrieb in unbesetztem Raum]
   ├── Aktive Nutzdaten-Clients: 0
   ├── Gesamte AirTime-Auslastung: 0,3 % (extrem niedrig)
   ├── Gesendete Rahmen: Fast ausschließlich Beacon- & Management-Frames
   └── Berechnete Tx Retry-Rate: > 30 %  ──► [FALSCHPUSITIVER "BAD"-ALARM IM DASHBOARD]
```

### Ursachenanalyse der Messwert-Verzerrung

1. **Dominanz von Management-Frames:** Wenn keine aktiven Endgeräte (iPads, Laptops) mit dem AP verbunden sind, überträgt das Radio fast ausschließlich periodische Beacon-Frames, Probe-Responses und Control-Frames.
2. **Fehlende adaptive Ratenanpassung:** Management-Frames werden vom Access Point mit niedrigen, hochrobusten Basis-Datenraten ausgesendet. Bricht ein einzelner Beacon-Frame aufgrund kurzer externer Störungen ab, fällt dieser statistisch bei einer extrem geringen Gesamtzahl an übertragenen Paketen überproportional ins Gewicht.
3. **Statistischer Bias:** Bei einer Gesamtauslastung von nur 0,3 % AirTime führen bereits wenige retransmittierte Beacons zu einer mathematischen Retry-Quote von über 30 %, obwohl im Raum keinerlei Netzwerkeinschränkung vorliegt.

Sobald sich Klassen im Raum befanden und reale Nutzdaten übertragen wurden, stieg die Gesamtzahl der Frames massiv an, wodurch die relativen Tx-Retry-Werte unter die kritische 30-%-Marke fielen und das Dashboard den Status wieder als „Unauffällig“ einstuften.


![UniFi Controller Dashboard – AP-Qualitätsmatrix im Leerlauf](Screenshot_2026-09-01_092753.png)
*Abbildung 2.1: Dashboard-Darstellung der AP-Qualität im Leerlauf. Trotz 0 verbundener Clients (Spalte "Clients: 0") werden hohe Retry-Raten (> 38 %) und schwache Signalwerte (-88 dBm) im Controller-Dashboard ausgewiesen.*


---

## 3. Produktive Performance & Physikalische Infrastruktur-Anbindung

Um festzustellen, ob den hohen Retry-Meldungen im Leerlauf ein physischer Defekt (wie beschädigte Patchkabel, fehlerhafte Switch-Ports oder PoE-Versorgungsengpässe) zugrunde liegt, wurden umfassende End-to-End-Belastungstests im leeren Raum durchgeführt.

### Testaufbau & Durchsatz-Ergebnisse

* **Infrastruktur-Anbindung:**
  * Access Points (Netgear WAC720 / UniFi U7 Pro Max) sind jeweils mit **1 GbE (1.000 Mbit/s Full-Duplex)** an die Access-Switches angebunden.
  * Switch-Uplinks und Core-Trunks (Netgear M5300 / M4300) verfügen über **10 GbE (10.000 Mbit/s)** Glasfaser- bzw. LAG-Verbindungen.
* **Durchgeführte Basetests:**
  * Synthetische Bandbreitenmessungen via Speedtest.
  * Kontinuierliches Full-HD- und 4K-Videostreaming (YouTube FHD) über längere Zeiträume.
* **Testergebnis:**
  * Die Verbindungen verliefen absolut stabil, ohne Ruckeln, Paketverluste oder Stream-Abbrüche.
  * Ein physischer Kabel- oder Portdefekt an den AP-Zuleitungen konnte damit definitiv ausgeschlossen werden.

---

## 4. Multi-SSID-Problematik & AirTime-Flutung im Controller-Vergleich

Ein wesentlicher Unterschied zwischen den im Schulnetzwerk betriebenen WLAN-Arealen zeigt sich in der Konfiguration der ausgestrahlten SSIDs und deren Auswirkungen auf die AirTime-Kapazität.

### Gegenüberstellung der Netgear- und UniFi-Trakte

| Parameter / Merkmal | Netgear-Bereich (Hauptgebäude) | UniFi-Bereich (Flur / Neubau) |
| :--- | :--- | :--- |
| **Eingesetzte APs & Controller** | 38× Netgear WAC720/730 (WC7600V2 Controller) | 47× UniFi U7 Pro Max (UD1 Pro Max Controller) |
| **Ausgestrahlte SSIDs pro Band** | **8 SSIDs auf 2.4 GHz + 8 SSIDs auf 5 GHz (16 SSIDs gesamt)** | 6 SSIDs auf 5/6 GHz (kein 2.4 GHz im Flur) |
| **Beacon-Intervall / DTIM** | Beacon: 700 ms (5 GHz) / 320 ms (2.4 GHz), DTIM: 3 | Beacon: Standard (100 ms), DTIM: 1–3 |
| **Minimum Data Rate Tuning** | Nicht konfiguriert (Standard-Basisraten ab 1 Mbit/s) | Manuell anpassbar (Hi-Capacity Tuning) |
| **mDNS / Multicast-Filterung** | Multicast-Rate-Limiting aktiv (300 pps auf 5 GHz) | mDNS-Übertragung auf 2 SSIDs beschränkt |

### Der Overhead von 16 VAPs auf die AirTime

In der Fachliteratur und den Hersteller-Guidelines gilt die Regel, dass pro Access Point **maximal 3 bis 4 SSIDs** betrieben werden sollten. Der parallele Betrieb von 16 SSIDs (Virtual Access Points) auf den Netgear WAC720 APs führt dazu, dass das Übertragungsmedium kontinuierlich mit Management-Beacons geflutet wird:

$$\text{Beacon-Overhead} \propto N_{\text{SSID}} 	imes \frac{1}{R_{\text{MinDataRate}}}$$

Da Beacons mit der niedrigsten Pflichtdatenrate gesendet werden, verbrauchen 16 SSIDs bereits im Leerlauf einen beträchtlichen Teil der verfügbaren Funk-Sendezeit (AirTime). In Stoßzeiten (10:00 – 12:00 Uhr) bei hoher Schülerdichte führt das Zusammentreffen von Beacon-Overhead, mDNS-Multicast-Bursts und unzureichender Multicast-zu-Unicast-Konvertierung zu temporärer AirTime-Erschöpfung und Verbindungsabbrüchen.

---

## 5. Methodische Konsequenzen & Empfohlene Capture-Strategie

Aus den Beobachtungen des Controller-Dashboards ergeben sich klare Handlungsempfehlungen für die künftige Fehlersuche und Netzwerkanalyse im Schulumfeld:

1. **Keine Fehlinterpretation von Leerlauf-Retries:** Hohe Tx-Retry-Werte im Dashboard dürfen ohne anwesende Clients nicht als Netzwerkschaden gewertet werden.
2. **Messungen ausschließlich unter Real-Last:** Eine valide Bewertung der WLAN-Qualität, der AirTime-Reserven und des Roaming-Verhaltens ist nur während des regulären Unterrichtsbetriebs bei voller Schüler- und iPad-Belegung möglich.
3. **Fokussierung auf AP-nahe Packet Captures:** Zentrale Firewall-Captures (z. B. auf pfSense) zeigen keine WLAN-Spezifischen Re-Transmissions, Probe-Requests oder Deauthentifizierungs-Frames. Künftige Diagnosen müssen bevorzugt durchgeführt werden über:
   * WLAN-Monitor-Captures direkt auf der Funkstrecke (z. B. mittels Raspberry Pi *wifi-airwatch* auf festen Kanälen).
   * AP-interne Packet Captures (`ftbr_cli` / UniFi AirView).
   * Port Mirroring direkt am Access-Switch-Port des betroffenen APs.
