# Leitfaden & Best Practices: Soll-Konzept für moderne Schulnetzwerke

## 1. Referenzierte Quellen & Weblinks

- [Konfiguration Cisco AP - Administrator.de](https://administrator.de/forum/konfiguration-cisco-ap-93262289611.html)
- [Leitfaden „Gebäudeinfrastruktur“ - ExpeditionBD / ForumBD](https://expedition.forumbd.de/materials/gebaeudeinfrastruktur/)
- [MSSID und die Kanalverteilung - Administrator.de](https://administrator.de/forum/mssid-und-die-kanalverteilung-668262.html)
- [Netzwerk - ICT-Coach Kanton Zürich](https://ict-coach.ch/zh/basisinfrastruktur/netzwerk/)
- [Netzwerke – unsere-schule.org](https://unsere-schule.org/schule-und-it/hardware/netzwerke/)
- [Optimale WLAN-Planung für Schulen – INES IT / DigitalPakt Schule](https://www.ines-it.de/news/optimale-wlan-planung-fuer-schulen-digitalpakt-schule-foerdert-digitales-klassenzimmer/)
- [Schul-WLAN Netzwerkkonfigurationen – endooSpot](https://endoospot.de/schulnetzwerke/)
- [Strukturierte Verkabelung – Lehrerfortbildung Server Baden-Württemberg](https://lehrerfortbildung-bw.de/st_digital/tablet/anleitungen/infrastruktur/verkabelung.html)
- [Use AirPlay with Apple devices – Apple Platform Deployment Support](https://support.apple.com/en-euro/guide/deployment/dep9151c4ace/web)
- [Wie auch Sie ein modernes Schulnetzwerk aufbauen! – Symago](https://www.symago.de/blog/das-moderne-schulnetzwerk/)
- [WLAN an Schulen – Fragen-Checkliste zur Planung (LMZ Baden-Württemberg PDF)](https://www.lmz-bw.de/fileadmin/user_upload/Downloads/Handouts/WLAN/2019-11-04-WLAN-Checkliste.pdf)
- [Whitepaper: Sicheres WLAN an Schulen (OctoGate PDF)](https://www.octogate.de/wp-content/uploads/2023/08/Whitepaper_Sicheres-WLAN-an-Schulen.pdf)
- [Leitfaden Technische Infrastruktur (Schultransform / Bündnis für Bildung e.V. PDF)](https://www.schultransform.org/MediaBasePublic/show/61)

---

## 2. Grundlegende Netzwerkarchitektur & Physische Infrastruktur

Eine zukunftssichere und performante IT-Infrastruktur in Schulen basiert auf einer soliden passiven Gebäudeinfrastruktur. Während Drahtlosverbindungen die Flexibilität im Unterricht sichern, stellt das kabelgebundene Festnetz die verlässliche Backbone-Struktur dar, die hohe Bandbreiten störungsfrei transportieren kann.

### A. Passives Netz & Strukturierte Verkabelung
Wie in den Richtlinien der Lehrerfortbildung Baden-Württemberg sowie des Bündnisses für Bildung hervorgehoben wird, bildet eine strukturierte Verkabelung nach gängigen Standards (EN 50173-1, TIA/EIA 568) das Fundament jedes Schulnetzes. 

* **Geschichtete Hierarchie:** Das physikalische Netzwerk sollte in einer klaren Ebenenstruktur aufgebaut sein und als Faustregel nicht mehr als drei hintereinander geschaltete Switch-Ebenen aufweisen, um Kaskadierungs-Engpässe und Latenzprobleme zu vermeiden.
* **Glasfaser-Backbone:** Die Verbindung zwischen verschiedenen Gebäudeteilen oder Etagenverteilern erfolgt idealerweise über Multimode-Glasfaserkabel (FTTx/Dark Fiber), um Strecken über 100 Meter zu überbrücken und Bandbreiten von mindestens 1 bis 10 Gbit/s zu sichern.
* **Ethernet-Anschlüsse:** Die Primärverkabelung zu Endgeräten, Dosen und Access Points ist mindestens in Kategorie Cat.5e, idealerweise Cat.7 mit Gigabit-Fähigkeit auszuführen.
* **Power over Ethernet (PoE / PoE+):** Sämtliche Switche zur Anbindung von Access Points müssen PoE-fähig sein. Dies ermöglicht die gleichzeitige Strom- und Datenversorgung über ein einziges Ethernet-Kabel. Beim Einsatz von PoE-Switches ist auf eine ausreichende Belüftung der Verteilerschränke zu achten, da diese Geräte eine höhere Abwärme erzeugen.

### B. Breitband- & Internetanbindung
Die Internetanbindung bildet an vielen Schulstandorten den primären Nadelöhr-Faktor. Das Landesmedienzentrum Baden-Württemberg und der Medienentwicklungsplan empfehlen folgende Orientierungswerte:

* **Bandbreitenmessung:** Als Richtwert gilt ein symmetrischer Bandbreitenbedarf von ca. **1 Mbit/s pro aktivem Nutzer**. Bei einer Schulgröße von 600 bis 1.000 Schülern ist ein direkter Glasfaseranschluss (FTTH/FTTB) mit 1 Gbit/s unumgänglich.
* **Mindestanforderungen:** Kleinere Standorte sollten über mindestens 100 Mbit/s im Download und 40 Mbit/s im Upload verfügen.
* **Redundanz:** Zur Absicherung des Unterrichts gegen Leitungsausfälle empfiehlt sich ein zweiter Internetanschluss oder ein LTE/5G-Fallback-Router.

---

## 3. Logische Netzsegmentierung & VLAN-Struktur

Ein einziges flaches Netz für alle Geräte stellt ein erhebliches Sicherheits- und Performance-Risiko dar. Die Trennung der Netzbereiche über virtuelle Netzwerke (VLANs nach IEEE 802.1Q) ist nach den Richtlinien aller Bundesländer verpflichtend.

| Netzsegment | Zweck & Zugriffskreis | Sicherheits- & Funktionseigenschaften |
| :--- | :--- | :--- |
| **Verwaltungsnetzwerk** | Schulleitung, Sekretariat, ASV-Server, Verwaltung | Streng isoliert, personenbezogene Daten, nur kabelgebunden oder via VPN erreichbar. |
| **Pädagogisches Netzwerk** | Lehrkräfte, Unterrichtsräume, schuleigene Laptops/Tablets | Zugriff auf Schulserver, Tauschlaufwerke, Drucker und Präsentationsmedien. |
| **Schüler-/BYOD-Netzwerk** | Private Endgeräte von Schülern und Lehrkräften | Reiner Internetzugang, Isolation vom internen Verwaltungs- und Pädagogiknetz. |
| **Gästereichweiten-Netz** | Besucher, Elternabende, externe Referenten | Zeitlich beschränkter Zugang über Voucher/Tickets, kein Zugriff auf interne Ressourcen. |

### A. Dreigliedrige Netztrennung
Aus den Vorgaben zur IT-Sicherheit an Schulen ergibt sich das Standardmodell der dreigliedrigen Struktur:
1. **Verwaltungsnetz:** Beinhaltet schutzbedürftige Verwaltungsdaten. Ein Zugriff aus dem WLAN oder dem Schülernetz muss technisch ausgeschlossen sein.
2. **Pädagogisches Netz:** Verbindet schuleigene Arbeitsplatz-PCs, Fachklassen und vom Schulträger gemanagte Mobilgeräte.
3. **BYOD-/Gästebereich:** Nimmt unkontrollierte Fremdgeräte auf und schützt das Gesamtsystem vor eingeschleppten Viren und Malware.

### B. Layer-3 Switching & Hardware-Routing
Um die verschiedenen VLANs kontrolliert miteinander zu verbinden, kommt auf der ersten Netzwerkebene ein **Multilayer- / Layer-3-Switch** mit integrierten Filterregeln zum Einsatz. Das Layer-3-Switching ermöglicht ein schnelles, hardwareunterstütztes Routing zwischen den Pädagogik-Segmente, während unberechtigte Querverbindungen zur Verwaltung blockiert werden.

---

## 4. Professionelle WLAN-Infrastruktur & Funkplanung

Der Aufbau eines schulischen WLANs unterscheidet sich grundlegend von Heimanwendungen, da auf engem Raum extrem hohe Client-Dichten abgefedert werden müssen.

### A. Dichteorientierte Funkplanung
* **1 Access Point pro Klassenraum:** Anstelle einer rein flächendeckenden Ausleuchtung mit wenigen Hochleistungs-APs empfiehlt sich die 1:1-Ausstattung (1 Access Point pro Unterrichtsraum). Durch die Reduzierung der Sendeleistung pro AP wird die Strahlenbelastung minimiert und die verfügbare Bandbreite optimal auf die Raumkapazität verteilt.
* **Frequenzband-Priorisierung:** Das Unterrichtsnetz muss primär auf das **5-GHz-Frequenzband** (80 MHz Kanalbreite / 802.11ac/ax) setzen. Das 2,4-GHz-Band ist aufgrund von Überlastung und geringer Kanalanzahl nur als Ergänzung zu betrachten.
* **Band Steering & Belastungsausgleich:** Das WLAN-System muss Band Steering beherrschen, um moderne Endgeräte automatisch in das leistungsstärkere 5-GHz-Band zu lenken.

### B. Kanalverteilung & Multi-SSID (MSSID)
Wie in den Fachthemen zur MSSID-Konfiguration dargelegt, gilt bei der Funkkanal-Zuordnung ein zentraler Grundsatz:
* **Identischer Kanal pro physischem AP:** Alle virtuellen SSIDs (z. B. Pädagogik, Schüler, Gäste), die von *demselben* physischen Access Point ausgestrahlt werden, arbeiten auf der genau gleichen Frequenz.
* **Kanalabstand zwischen Räumen:** Die Abstandsregeln (4er- oder 5er-Regel für überschneidungsfreie Kanäle) werden ausschließlich zwischen benachbarten *physischen* Access Points angewendet.

---

## 5. Authentifizierung, Netzwerksicherheit & Inhaltsfilterung

### A. Authentifizierungs-Verfahren
* **802.1X / RADIUS:** Schuleigene Geräte authentifizieren sich im pädagogischen WLAN idealerweise via WPA2/WPA3-Enterprise über einen zentralen RADIUS-Server oder gerätespezifische Zertifikate.
* **Captive Portal & Voucher:** Für den Gast- und BYOD-Zugang kommen Vorschaltseiten (Captive Portals) mit zeitbegrenzten Vouchern oder Einmal-Passwörtern zum Einsatz.

### B. Wandel bei der Inhaltsfilterung & Netzwerksicherheit
Die stetig zunehmende Verschlüsselung des Webinhalts erfordert eine Anpassung klassischer Schutzkonzepte:
* **Grenzen klassischer URL-Filter:** Da HTTPS-Traffic verschlüsselt ist, sind einfache Webfilter auf Firewalls heute wirkungslos.
* **DNS-Filterung:** Lösungen wie Cisco Umbrella oder integrierte Router-Filter sperren ungewollte Domains bei der DNS-Abfrage. Durch das Aufkommen von verschlüsseltem DNS (DoH/DoT) gewinnen künftig jedoch serverseitige und endgerätebasierte Filter an Bedeutung.
* **Jugendschutzfilter:** Im Schülernetz ist ein zertifizierter Jugendschutzfilter (z. B. BPjM-Modul mit über 81 Mio. gefilterten URLs) Pflicht.
* **Flussüberwachung (IPFIX):** Anstelle rein statischer Firewalls rückt die automatische Analyse von Netzwerkflüssen zur Schadsoftware-Erkennung in den Fokus.

---

## 6. Einbindung von Präsentationsmedien & AirPlay-Diensten

Ein häufiger Engpass im digitalen Unterricht ist die drahtlose Bildschirminhalt-Übertragung (AirPlay / Screen Mirroring) von Schüler- und Lehrer-Tablets auf Apple TVs, AirServer oder interaktive Displays.

### A. Discovery-Mechanismen & mDNS-Reflector
* **Bonjour & Multicast:** Apple AirPlay nutzt mDNS (Multicast DNS) zur Erkennung von Empfängern. Da Multicast-Pakete standardmäßig nicht über VLAN-Grenzen geroutet werden, müssen Geräte und Displays entweder im selben IP-Subnetz liegen oder über einen **mDNS-Reflector (z. B. Avahi)** gekoppelt werden.
* **Bluetooth Low Energy (BTLE):** Apple-Geräte können nahegelegene Apple TVs auch über Bluetooth LE entdecken und die IP-Adresse direkt für den Verbindungsaufbau nutzen, ohne dass Bonjour im LAN aktiv sein muss.

### B. Fallstrick "Client Isolation"
In öffentlichen WLAN-Netzen wird häufig *Client Isolation* aktiviert, um die direkte Kommunikation zwischen Endgeräten zu unterbinden. **Achtung:** Dies blockiert auch die Verbindung zwischen Tablets und drahtlosen Präsentationsgeräten. Für Klassenräume muss die Kommunikation zu Präsentationsmedien gezielt freigeschaltet werden.

---

## 7. Server, Cloud, MDM & Arbeitsplatz-Management

### A. Identity- & Access-Management (IAM)
Eine zentrale Benutzerverwaltung (z. B. paedML, Active Directory, IServ) stellt sicher, dass Schüler und Lehrkräfte personalisierte Logins erhalten. Damit verbunden sind personalisierte Netzwerklaufwerke sowie Tauschverzeichnisse für Klassen und Fachschaften.

### B. Mobile Device Management (MDM) & Selbstheilender Festplattenschutz
* **MDM-Systeme:** Zur Verwaltung von Tablet-Klassensätzen (z. B. iPads) ist ab ca. 10 Geräten ein MDM (z. B. Relution, Jamf, MobileIron) erforderlich, um Apps, Sicherheitsupdates und Konfigurationen zentral über das Netz auszurollen.
* **Festplattenschutz & Imaging:** Stationäre PCs in Computerräumen sollten mit einem selbstheilenden Festplattenschutz ausgestattet sein, der das System bei jedem Neustart in den sauberen Ursprungszustand zurücksetzt.
