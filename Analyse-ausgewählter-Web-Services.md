# **Datenverwaltung**
# **Kalender**
# **Google Calendar API**
**Ziel**: Semi-GlobalerKalender für Termine, Wenn User einen Post veröffentlicht, wird das Datum automatisch in den Kalender eingetragen.

**Bereitstellung folgener Daten:** Alle Hosts die an einem bestimmten Termin spielen wollen.

**Bereitgestellte Funktionen:** Hosts erstellen einen Post wodurch sie Mitspieler suchen.
Es besteht die Möglichkeit dann automatisch den Post Zeitraum in einen Globalenkalander eintragen zu lassen. User die auf der Suche nach Mitspielern für einen ganz bestimmten Zeitraum sind, haben dann die Möglichkeit den Post von einem bestimmten Termin anzeigen zu lassen.

**Zugrundliegendes Datenmodell:** Schema für Node.js jeweilsdokumentiert (https://developers.google.com/google-apps/calendar/quickstart/nodejs)


# **Verwaltung/Funktionaltiaet**
# **Steam Web API**
**Ziel**: User die nach anderen Spielern suchen, können schneller und einfacher auch über andere Dienste direkt in der App in kontakt tretten (bsp. durch einbindung von steamprofilen,xbox live, psn)

**Bereitstellung folgener Daten:** Useraccounts von Drittanbietern

**Bereitgestellte Funktionen:** Hostuser haben in ihrenprofilen eine Einbindungungsmöglichkeit ihrer Spieleraccounts auf diversen Platformen(hier nur steam). Leute die interresse an der Lobby haben, können so einfach in Kontakt tretten über andere Platformen.

**Zugrundliegendes Datenmodell:** Schema für HTTP basierte einbindung jeweils Dokumentiert (https://partner.steamgames.com/documentation/webapi)