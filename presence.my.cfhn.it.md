Service, der anzeigt, welche Mitglieder gerade im Cowo anwesend sind.
# Datenmodell
```json
[{
    "username": "Benutzername des Mitglieds",
    "name": "Name des Mitglied",
    "lastSeen": "ISO8601 Timestamp, an dem das Mitglied zuletzt vom Unifi Controller gesehen wurde"
}]
```
# Konsumenten
* CfH Anwesenheit Telegram Bot (https://t.me/cfhPresenceBot)
* nickvergessens Anwesenheitsstatistik

# Geplante Features
* Anwesenheitsdaten nur nach Login
* Selbst-Registrierung von MACs