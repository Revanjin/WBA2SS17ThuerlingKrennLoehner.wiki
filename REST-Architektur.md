## REST-Architekturstil

_(Representational State Transfer)_

|HTTP Methode|Ressource|Bedeutung|Content-Type(res)|Content-Type(req)|
|---|---|---|---|---|
|GET|/|Startseite wird angezeigt.  Falls noch nicht eingeloggt,  <br/> zeige Möglichkeiten auf zum Login/Register Steamlogin   |application/json   |   |
|GET|/register|Registrierungsform wird angezeigt   |text/html|   |
|POST|/register|Registrierung absenden|   |application/json   |
|GET |/login|Login wird angezeigt|text/html | |
|POST|/login|Login absenden||application/json|