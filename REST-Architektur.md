## REST-Architekturstil

_(Representational State Transfer)_

|HTTP Methode|Ressource|Bedeutung|Content-Type(res)|Content-Type(req)|
|---|---|---|---|---|
|GET|/|Startseite wird angezeigt.  Falls noch nicht eingeloggt,  <br/> zeige Möglichkeiten auf zum Login/Register Steamlogin   |application/json   |   |
|GET|/register|Registrierungsform wird angezeigt   |text/html|   |
|POST|/register|Registrierung absenden|   |application/json   |
|GET |/login|Login wird angezeigt|text/html | |
|POST|/login|Login absenden||application/json|
|GET|/logout|User wird ausgeloggt||
|GET|/dashboard|Dashboard wird angezeigt|application/json||
|GET|/profile|Benutzerprofil wird angezeigt|application/json ||
|GET|/profile/profilID|Benutzerprofil mit ID XY wird angezeigt|application/json||
|GET|/profile/edit|Profileinstellungen werden angezeigt|text/html||
|PUT|/profile/edit|Profildaten werden abgespeichert||application/json|
|DELETE|/profle/edit|Profildaten werden gelöscht||application/json|
|GET|/profile/posts|Posts des eigenen Profils werden angezeigt|application/json||
|GET|/create|Seite um Beiträge zu erstellen wird angezeigt|text/html||
|POST|/create|Neuer Beitrag wird aufgegeben||application/json|
|GET|/posts| Liste aller Beiträge wird angezeigt|application/json||
|GET|/posts/postID| Beitrag mit ID XY wird angezeigt|application/json||
|PUT|/posts/postID| Besitzer kann Post verändern </br> Betrachter kann auf Post reagieren||application/json|
|DELETE|/posts/postID| Besitzer kann Post löschen||application/json|