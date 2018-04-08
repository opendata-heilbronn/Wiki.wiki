# Server
## HP Server
Verwendungszweck
- Docker Host
- Portainer

| Technische  | Daten                                                         |
| ------------|---------------------------------------------------------------|
| Modell      | HP ProLiant ML350p Gen8 Rack                                  |
| CPU         | Intel Xeon E5-2630L (2.0GHz, 6-core)                          |
| RAM         | 4x 4GB PC3-12800R (DDR3-1600, Registered ECC)                 |
| Festplatten | RAID1: 2x SSD (120GB), RAID0: 1x HDD (230GB)                  |
| Ethernet    | 4x 1GBit/s (1 angeschlossen), 1x iLo (angeschlossen)          |
| OS          | Ubuntu Server 16.04 LTS                                       |

## Bambus
Verwendungszweck
- Aktuell Baustelle
- geplant: dedizierter CAD-Rechner

| Technische  | Daten                                                         |
| ------------|---------------------------------------------------------------|
| Modell      |                                                               |
| CPU         |                                                               |
| RAM         |                                                               |
| Festplatten |                                                               |
| Ethernet    |                                                               |
| OS          | Geplant: Windows Server 2016                                  |

## RGB Pi
Verwendungszweck: 
- [Steuerung für RGB Streifen](http://192.168.178.168:8082/devices)
- [Unifi Controller](https://192.168.178.168:8443)

Hardware: Raspberry Pi Model \[?]

# Netzwerk
## Core Switch
IP: \[?]

| Port Nr | Ziel                        | Gerät(e)                 |
|--------:|-----------------------------|--------------------------|
| 1       |                             |                          |
| 2       |                             |                          |
| 3       |                             |                          |
| 4       |                             |                          |
| 5       |                             |                          |
| 6       |                             |                          |
| 7       |                             |                          |
| 8       |                             |                          |
| 9       |                             |                          |
| 10      |                             |                          |
| 11      |                             |                          |
| 12      |                             |                          |
| 13      |                             |                          |
| 14      |                             |                          |
| 15      |                             |                          |
| 16      |                             |                          |
| 17      |                             |                          |
| 18      |                             |                          |
| 19      |                             |                          |
| 20      |                             |                          |
| 21      |                             |                          |
| 22      |                             |                          |
| 23      |                             |                          |
| 24      |                             |                          |

## Load Balancer
IP: [192.168.178.1](http://192.168.178.1)
Services:
- DHCP

| Port Nr | Ziel | Gerät |
|--------:|------|-------|
| 1       |      |       |
| 2       |      |       |
| 3       |      |       |
| 4       |      |       |

# ToDos
- [ ] Namensschema entwerfen
- [ ] Infos vervollständigen
- [ ] Festplatten für HP beschaffen
- [ ] VPN für Remote-Zugriff
- [ ] Monitoring aufbauen
- [ ] Ports und Dosen dokumentieren, bzw Übertragen, Info im Serverschrank