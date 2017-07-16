**FM²**(Find Mates For Matches) soll eine Möglichkeit anbieten in der Gamer neue Gamer kennenlernen können um eine neue Kameradschaft für Ranglistenspiele oder für Casual Games abzuschließen. Das soll den Prozess nicht einschränken. Ähnlich wie bei [Blablacar](https://blablacar.de) soll es dem Nutzer ermöglichen einen Post (mit ggf. Rang oder Casualplay) auf der Seite hinterlassen damit Spielersuchende Gamer schneller zueinander finden können.

Die Anwendungslogik unseres verteilten Systems könnte dem Client-Nutzer potenzielle Matchmakingpartner auf vergleichbarem Skilllevel anzeigen.

User bekommen den zusätzlichen Dienst zur verfügung gestellt, wenn sie einen Post veröffentlichen, werden die Daten automatisch in einen Kalender eingetragen, andere User die nun nach Partnern suchen können Lobbys nun nach bellibiegen, evtl. Vestehende, Terminen filtern.

***
BEISPIELSZENARIO

Kevin ist gelangweilt. Er spielt tagtäglich Overwatch und hat aufgrund seiner Spätschichten nur morgens Zeit um zu spielen. Keiner seiner Freunde ist um diese Uhrzeit online und deswegen muss er immer alleine spielen. Er braucht eine Möglichkeit mit der er neue Leute kennenlernen kann denen es eventuell genau so ergeht.

***

Grobes Beispiel eines Posts:

| Name | Spiel | Mode | Rang |
| --- | --- | ---- | --- |
| abcde | Overwatch | Rank | 3500 |
| fghij | Overwatch | Casual | N/A  |

***

**SRP Analyse**

Dienstgeber

    Der Dienstgeber stellt die Datenbank für Nutzer zur Verfügung
    Der Dienstgeber stellt die Datenbank für Posts und speichert diese
    Der Dienstgeber stellt die Posts zur Verfügung
    Der Dienstgeber stellt einen Timer für die Posts zur Verfügung (Posts sollten max.24h aktiv sein)
    Der Dienstgeber verwaltet und bearbeitet Posts
    Der Dienstgeber verwaltet Spielnamen, Modus und Rang
    Der Dienstgeber vergleicht Posts um doppelte Posts zu vermeiden

Dienstnutzer

    Der Dienstnutzer filtert Einträge aus der Datenbank, die ihm vom Dienstgeber bereitgestellt werden
    Der Dienstnutzer benutzt eine ??? API, um dem Benutzer zu zeigen, wie lange ein Post noch offen ist?
    Der Dienstnutzer entfernt und fügt Posts/Informationen der Datenbank für Posts hinzu
    Der Dienstnutzer sucht nach bestimmten Spiel/Rang/Modus
    Der Dienstnutzer hebt mehrere optimierte anzeigen(durch ein Algorythmus) hervor
    Der Dienstnutzer legt eine „Wunschliste“ mit Gegenständen an, die er ausleihen möchte, aber die zurzeit nicht zur Verfügung stehen

***
***

**Dienstnutzer**

Die Website soll verschiedenste Daten wie Namen, Spiele, Rang und Spieltyp verwalten und filtern können, sodass nur relevante Informationen zu der Matchmakingsuche angezeigt werden. Mitglieder der Seite können Einträge verfassen oder auf interessante Beiträge reagieren.

**Dienstanbieter**

Beiträge werden in einer Datenbank gespeichert.
Der Dienstanbieter verwaltet die Informationen über Nutzer

Konzeptergänzung:

Wir haben uns dazu entschlossen jetzt nur eine Plattform zu liefern in dem Spieler Posts von anderen Spielern sehen können die ein Beliebiges Spiel spielen möchten.
Der Nutzer bekommt die möglichkeit mit dem ersteller eines Posts in kontakt zu tretten und sieht vorher schon genauere details, die seinen eigenen Gewohnheiten evtl. Bestmöglich enstprechen.
Auf Serverebene, werden alle Post gesammelt gezählt Sotiert und identifizierbar für den Nutzer gemacht und Global dargestellt.