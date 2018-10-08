My CFHN wird die neue self-service Plattform für Mitglieder des Vereins.
Über die Plattform soll es möglich sein bestimmte Services (git, wiki, blog) in Anspruch zu nehmen und eigene Daten zu pflegen.

## Backend-Entwicklung
Entwickelt wird die Plattform als einzelne Microservices. Jeder Service bildet dabei einen Use-Case ab. Dieses Konzept soll eine einfache Erweiterung sicherstellen. Weiterhin können so viele Entwickler in unterschiedlichen Sprachen etwas zur Plattform beitragen.

## Frontend-Entwicklung
Für die Entwicklung des MyCFHN Frontends muss noch ein Konzept ausgearbeitet werden, das es erlaubt, unterschiedliche Microservices in einem Frontend zu vereinen. Eine Möglichkeit wären hier Angular 6 Libraries, die jeweils microservice-spezifische Funktionalitäten einbauen könnten.

## Deployment
Das Deployment eines Services erfolgt als Docker Container auf dem CFHN-Server. Das Bauen und Deployen erfolgt über die CFHN Gitlab Instanz.

## Infrastruktur
Folgende Infrastruktur steht für MyCFHN bereit
 - Gitlab zum Bauen und Deployen
 - Docker Host für das Deployment
 - LDAP Server mit Mitgliederstammdaten
 - InfluxDB/Grafana zum Visualisieren
 - Traefik als Reverse Proxy, Load Balancer, SSL Termination (Let's Encrypt)
 - VPN auf den Raspberry Pi im Cowo

Bei weiteren Infrastruktur-Wünschen, bitte auf den Infrastruktur-Verantwortlichen/ein Vorstandsmitlglied zugehen.