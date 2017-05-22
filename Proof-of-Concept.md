# Die Verwendung von Google Calendar API zur Realisierung unseres Projekts

Mit der Google Calendar API können wir auf den Kalender der Nutzer zugreifen. Das ermöglicht uns eine übersichtliche Anwendung zur erstellen mit der die User sich untereinander zeitgezielt zum Zocken verabreden können. 

Was Google Calendar API ist können sie in unserem Wiki nachlesen.
[HIER](https://github.com/Revanjin/WBA2SS17ThuerlingKrennLoehner/wiki/Analyse-ausgew%C3%A4hlter-Web-Services).

Die API bietet uns somit die Möglichkeit den User darauf hinzuweisen, welche Spieler für sie in Frage kommen könnte. Durch einen kleinen algorythmus, der auslesen kann wann ein Spieler Zeit hat und wann man selbst Zeit hat,  kann das System gegebenenfalls auch diese Daten filtern.


***

    # CALENDAR LIST

| Methode | HTTP Request | Beschreibung |
|---------|--------------|--------------|
| delete | DELETE users/me/calendarsList/calendarId | einen Eintrag eines Nutzers löschen aus seiner CalendarList |
| get | GET users/me/calendarsList/calendarId | holt einen Eintrag eines Nutzers aus der CalendarList |
| insert | POST users/me/calendarsList | erstellt einen Eintrag in die CalendarList hinzu |
| list | GET users/me/calendarsList | holt Einträge aus einer CalendarList  |
| patch | PATCH users/me/calendarsList/calendarId | ein Eintrag eines Nutzers wird in seiner CalendarList geupdated, hierbei wird auch die patch-semantik unterstützt |
| update | PUT users/me/calendarsList/calendarId | ein Eintrag eines Nutzers wird in seiner CalendarList |
| watch | POST users/me/calendarsList/watch | schaut nach änderungen in den ressourcen der CalendarList |


    # CALENDAR

| Methode | HTTP Request | Beschreibung |
|---------|--------------|--------------|
| delete | DELETE /calendars/calendarId | Löscht einen sekundären calendar. calendars.clear um alle events eines primären calendars zu löschen |
| clear | POST /calendars/calendarId/clear | leert einen primären calendar. Diese Operation löscht alle events die mit dem Primären Calendar des Accounts stehen |
| get | GET /calendars/calendarId | fügt die Metadaten für einen Kalendar hinzu |
| insert | POST /calendars/calendarId | erstellt einen zweiten/sekundären calendar |
| patch | PATCH /calendars/calendarId | Updated Metadaten für einen calendar. Diese Methode unterstützt die patch-semantik |
| update | PUT /calendars/calendarId | Updated die Metadaten für einen Kalendar |



    # EVENTS

| Methode | HTTP Request | Beschreibung |
|---------|--------------|--------------|
| delete | DELETE /calendars/calendarId/events/eventId | löscht ein Event |
| get | GET /calendars/calendarId | fügt ein Event in einem Kalendar hinzu |
| insert | POST /calendars/calendarId/events | erstellt ein Event |
| list | GET /calendars/calendarId/events | shows all Events |
| patch | PATCH /calendars/calendarId/events/eventId | Updated ein Event. Diese Methode with von der patch-semantik unterstützt |
| update | PUT /calendars/calendarId/events/eventId | Updated ein Event |
| watch | POST /calendars/calendarId/events/watch | schaut nach änderungen in den ressourcen der Events |
