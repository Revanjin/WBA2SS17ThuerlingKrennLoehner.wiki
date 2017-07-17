# **Bemerkung** 
Ich habe es nicht geschafft eine API in das Projekt einzubinden. 
Die unten stehenden Web Services sind eine Idee von Dennis Löhner und sind nicht im Quellcode zu finden.
gez. Christian Krenn
----------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------




**Datenverwaltung**
**Kalender**
**Google Calendar API**
**Ziel**: Semi-GlobalerKalender für Termine, Wenn User einen Post veröffentlicht, wird das Datum automatisch in den Kalender eingetragen.

**Bereitstellung folgener Daten:** Alle Hosts die an einem bestimmten Termin spielen wollen.

**Bereitgestellte Funktionen:** Hosts erstellen einen Post wodurch sie Mitspieler suchen.
Es besteht die Möglichkeit dann automatisch den Post Zeitraum in einen Globalenkalander eintragen zu lassen. User die auf der Suche nach Mitspielern für einen ganz bestimmten Zeitraum sind, haben dann die Möglichkeit den Post von einem bestimmten Termin anzeigen zu lassen.

**Zugrundliegendes Datenmodell:** Schema für Node.js jeweilsdokumentiert (https://developers.google.com/google-apps/calendar/quickstart/nodejs)


# **Verwaltung/Funktionalität**
# **Steam Web API**
**Ziel**: User die nach anderen Spielern suchen, können schneller und einfacher auch über andere Dienste direkt in der App in kontakt tretten (bsp. durch einbindung von steamprofilen,xbox live, psn)

**Bereitstellung folgener Daten:** Useraccounts von Drittanbietern

**Bereitgestellte Funktionen:** Hosts haben in ihren Profilen eine Einbindungungsmöglichkeit ihrer Spieleraccounts auf diversen Platformen(hier nur steam). Leute die interresse an der Lobby haben, können so einfach in Kontakt treten über andere Platformen.

**Zugrundliegendes Datenmodell:** Schema für HTTP basierte einbindung jeweils Dokumentiert (https://partner.steamgames.com/documentation/webapi)


***

## REST SPEZIFIKATIONEN ZUR GOOGLE CALENDAR API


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
