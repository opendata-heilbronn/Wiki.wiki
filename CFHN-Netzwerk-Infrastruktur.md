# Server
## HP Server
Verwendungszweck
- Docker Host
- [Portainer](http://192.168.178.5:9000)
- [Chronograf](http://192.168.178.5:8888)
- [Grafana](http://192.168.178.5:3000)
- Influx (:8086)
- MariaDB (:3306)
- DNS (:53)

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
| 1       | PP2.1                       |                          |
| 2       | PP2.2 Fablab                | Fablab AP                |
| 3       | PP2.3                       |                          |
| 4       | Serverschrank               | HP iLo                   |
| 5       | PP1.5                       |                          |
| 6       | PP1.6 Meeting-Raum          |                          |
| 7       |                             |                          |
| 8       | PP1.8 Raum Adrian           | Unmanaged Switch, IP-Phone Adrian
| 9       | PP1.9                       |                          |
| 10      | Farmbot-Raum                | Pi Farmbot               |
| 11      |                             | FritzBox?                |
| 12      | PP1.12 Getränke             | MateLight Pi, Scanner    |
| 13      | PP1.21                      | "Büro"                   |
| 14      | Serverschrank               | RGB Pi                   |
| 15      | PP1.15                      | AP IOT                   |
| 16      | PP1.16                      | rb-hn-router1            |
| 17      | PP1.20                      | LoRa Gateway 1           |
| 18      |                             |                          |
| 19      | PP1.19                      | PoE=>UAP-AC-PRO=>AppleTV |
| 20      | Serverschrank               | Load balancer LAN        |
| 21      | PP1.18                      | ENVY, AP9                |
| 22      | 6. OG                       |                          |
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

# WiFi
## CoworkingHN
## CoworkingHN_5G
## Coworking_IOT

# ToDos
- [ ] Namensschema entwerfen
- [ ] Infos vervollständigen
- [ ] Festplatten für HP beschaffen
- [ ] VPN für Remote-Zugriff
- [ ] Monitoring aufbauen
- [ ] Ports und Dosen dokumentieren, bzw Übertragen, Info im Serverschrank