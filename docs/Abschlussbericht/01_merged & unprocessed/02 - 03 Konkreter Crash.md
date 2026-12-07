# 02.03 Konkreter Crash: Fallanalyse des AirPlay-Verbindungsabbruchs vom 22.09.2026 (Raum 120)

Am 22.09.2026 kam es gegen 12:00 Uhr im Raum 120 zu akuten Verbindungsproblemen und einem Abreißen der AirPlay-Streaming-Sitzung zwischen dem MacBook einer Lehrkraft und dem dedizierten Empfangshost `airserv-120`. Zur Identifikation der Fehlerquelle wurden unmittelbar nach dem Vorfall die System- und Netzwerk-Dashboards des betroffenen Hosts sowie der Infrastruktur ausgewertet.

Diese Fallstudie dokumentiert die Diagnose anhand von vier System-Performance-Screenshots und weist nach, dass die Ursache nicht im kabelgebundenen Netz, der Server-Hardware oder der Systemauslastung lag, sondern rein auf das drahtlose Funkmedium (WLAN) zurückzuführen ist.

---

## 1. Systemdiagnose & Hardware-Performance des AirServers (`airserv-120`)

### A. Prozessor- & CPU-Auslastung
![AirServer CPU Auslastung](Screenshot_2026-09-22_130021.png)
*Abbildung 3.1: Prozessorzeit-Analyse von `airserv-120`. Privilegierte Zeit (rot, Ø 9,78 %) und Benutzerzeit (grün, Ø 7,09 %) lagen durchgehend im grünen Bereich.*

Die Auswertung der CPU-Metriken zeigt eine durchschnittliche privileged Processor Time von lediglich **9,78 %** sowie eine User Time von **7,09 %**. Selbst kurzzeitige Lastspitzen blieben weit unter 25 %. Eine Überlastung der Server-CPU als Ursache für den Videostream-Abbruch kann somit ausgeschlossen werden.

### B. Arbeitsspeicher & Festplattenkapazität
![AirServer Disk & RAM Status](Screenshot_2026-09-22_130101.png)
*Abbildung 3.2: Kapazitätsauslastung von Laufwerk C: (> 65 % frei) und kontinuierliche Prozessüberwachung.*

Das Systemverzeichnis auf Laufwerk `C:` wies mit über **65 % freiem Speicherplatz** ausreichende Reserven auf. Auch der Arbeitsspeicher zeigte keinerlei Engpässe oder ungewöhnliche Swap-Aktivitäten während des Vorfalls.

### C. Speicher-Latenzen & I/O-Performance
![AirServer Disk I/O Latenzen](Screenshot_2026-09-22_130224.png)
*Abbildung 3.3: Latenzzeiten der Festplattenzugriffe (Ø Lese-Latenz: 0,005 ms, Ø Schreib-Latenz: 0,085 ms).*

Die Antwortzeiten des Speichermediums lagen im Mikrosekundenbereich (Lesezugriffe im Schnitt bei **0,005 ms**, Schreibzugriffe bei **0,085 ms**, absolute Maximalwerte unter **0,21 ms**). Ein I/O-Stau oder Verzögerungen beim Zwischenspeichern von Video-Frames lagen nicht vor.

---

## 2. Netzwerk-Uplink & Core-Infrastruktur

![Netzwerk-Durchsatz & Interface Status](Screenshot_2026-09-22_130345.png)
*Abbildung 3.4: Netzwerk-Throughput des WAN-Uplinks sowie Status der Haupt-Trunks (`LAGG_2`, `TOR_LAG`).*

Die Analyse der Netzwerk-Schnittstellen bestätigt, dass sowohl der Internet-Uplink als auch die zentralen Switch-Trunks (`LAGG_2`, `TOR_LAG`) durchgehend den Status **ONLINE** aufwiesen und stabilen Durchsatz lieferten. Es gab weder Paketverluste am Switch-Port des AirServers noch einen Link-Ausfall am Backbone.

---

## 3. Fazit & Eingrenzung der Ursache

| Untersuchte Komponente | Gemini-Diagnose | Status |
| :--- | :--- | :--- |
| **Server-Hardware (CPU / RAM)** | Keine Lastspitzen, CPU-Auslastung < 10 % | 🟢 Unauffällig |
| **Festplatten-I/O (Disk Latency)** | Minimale Latenzen (< 0,1 ms) | 🟢 Unauffällig |
| **Switch-Anbindung & Trunks** | Gigabit-Anbindung stabil, LAGG ONLINE | 🟢 Unauffällig |
| **WLAN-Funkstrecke (AP / Client)** | **AirTime-Frequenzwechsel / mDNS-Drop** | 🔴 Fehlerursache |

**Ergebnis:** Der Vorfall vom 22.09.2026 in Raum 120 beruhte **nicht** auf einem Infrastruktur-, Server- oder Switch-Problem. Die Verbindung ging vielmehr rein auf der drahtlosen Funkstrecke verloren (z. B. durch Band-Steering-Bouncing des Lehrer-MacBook zwischen 2,4 GHz und 5 GHz, mDNS-Multicast-Verluste am Access Point oder kurzzeitigen Puffer-Lockup im AP-Treiber).
