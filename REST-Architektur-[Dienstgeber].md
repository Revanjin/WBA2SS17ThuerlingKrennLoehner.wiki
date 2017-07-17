## REST-Architekturstil

_(Representational State Transfer)_

|HTTP Methode|Ressource|Bedeutung|Content-Type(res)|Content-Type(req)|HTTP-Statuscode - success| HTTP-Statuscode - error|
|---|---|---|---|---|---|---|
|GET|/|Infotext wird angezeigt  |text/plain   |application/json   |200 - OK|404 - Not Found|
|POST|/users|User registrieren|  application/json |application/json   |201 - Created|404 - Not Found|
|GET|/session|Infotext zur Ressource wird angezeigt   |text/plain| application/json  |200 - OK|404 - Not Found|
|POST|/session|User anmelden|   application/json   |application/json|202 - Accepted|404 - Not Found|
|DELETE|/session|User abmelden|text/plain |application/json|204 - No Content|404 - Not Found|
|GET|/posts|Beiträge anzeigen|application/json|application/json|200 - OK|404 - Not Found|
|POST|/posts|Beitrag hinzufügen|application/json |application/json|202 - Accepted|404 - Not Found|
|PUT|/posts|Beitrag ändern|application/json |application/json|200 - OK|404 - Not Found|
|DELETE|/posts/profilID|Beitrag löschen||application/json|204 - No Content|404 - Not Found|
