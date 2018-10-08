Authentifizierungs-Service, der von verschiedenen Services verwendet werden kann.

# Funktionsweise
Der Service setzt bei erfolgreicher Authentifizierung ein Json Web Token (siehe [Wikipedia: JWT](https://de.wikipedia.org/wiki/JSON_Web_Token)) in einem Cookie namens `cfhn`. Dieses ist für alle Webseiten unterhalb von `my.cfhn.it` zugreifbar. Falls dieses nicht vorhanden, abgelaufen oder ungültig ist, kann der Benutzer auf `https://login.my.cfhn.it` weitergeleitet werden. Dort befindet sich eine Login-Seite, auf der der Benutzer ein neues Token erstellen kann. Mit dem Parameter `redirect` kann der Benutzer danach wieder auf die ursprüngliche Webseite geleitet werden. Ohne diesen Parameter wird eine generische Erfolgsseite angezeigt.

Alternativ besteht die Möglichkeit über den Endpunkt `POST https://login.my.cfhn.it/login/token.json` mit dem folgenden JSON-Objekt den Benutzer manuell zu authentifizieren.
```json
{
    "username": "Benutzername",
    "password": "Passwort"
}
```
Nach Möglichkeit sollte die erste Option verwendet werden, da hier nur der Login-Service mit Benutzerdaten in Kontakt kommt und der Cookie eine Single-Sign-On Funktion erfüllt.

