**FM²**(Find Mates For Matches) soll eine Möglichkeit anbieten in der Gamer neue Gamer kennenlernen können um eine neue Kameradschaft für Ranglistenspiele oder für Casual Games abzuschließen. Das soll den Prozess nicht einschränken. Ähnlich wie bei [Blablacar](https://blablacar.de) soll es dem Nutzer ermöglichen einen Post (mit ggf. Rang oder Casualplay) auf der Seite hinterlassen damit Spielersuchende Gamer schneller zueinander finden können.

Die Anwendungslogik unseres verteilten Systems könnte dem Client-Nutzer potenzielle Matchmakingpartner auf vergleichbarem Skilllevel anzeigen.

User bekommen den zusätzlichen Dienst zur verfügung gestellt, wenn sie einen Post veröffentlichen, werden die Daten automatisch in einen Kalender eingetragen, andere User die nun nach Partnern suchen können Lobbys nun nach bellibiegen, evtl. Vestehende, Terminen filtern.

***
BEISPIELSZENARIO

Kevin ist gelangweilt. Er spielt tagtäglich Overwatch und hat aufgrund seiner Spätschichten nur morgens Zeit um zu spielen. Keiner seiner Freunde ist um diese Uhrzeit online und deswegen muss er immer alleine spielen. Er braucht eine Möglichkeit mit der er neue Leute kennenlernen kann denen es eventuell genau so ergeht.

***

Grobes Beispiel eines Posts:

| Spiel| Rang| Username|
| --- | --- | ---- | --- |
| Overwatch | 50000 | Felix |
| Counter Strike| Gold Nova Master | Crasher  |

***

**SRP Analyse**

Dienstgeber

    Der Dienstgeber stellt die Datenbank [MongoDB] für Nutzer zur Verfügung
    Der Dienstgeber stellt die Datenbank [MongoDB] für Posts und speichert diese
    Der Dienstgeber stellt eine Session zur Verfügung
    Der Dienstgeber stellt die Posts zur Verfügung
    Der Dienstgeber verwaltet, bearbeitet und löscht ggf. Posts
    Der Dienstgeber verwaltet die Session

Dienstnutzer

    Der Dienstnutzer entscheidet, ob die Antwort beim Aufruf einer Ressource als HTML oder JSON gesendet werden muss.
    Der Dienstnutzer prüft ob eine Session aktiv ist.
    Der Dienstnutzer stellt Posts, die ihm vom Dienstgeber verfügbar gemacht werden, in einer Liste bereit.
    Der Dienstnutzer entfernt und fügt Posts der Datenbank für Posts hinzu

***
***

**Dienstnutzer**

Die Website soll verschiedenste Daten wie Namen, Spiele und Rang verwalten können, sodass relevante Informationen zu der Matchmakingsuche angezeigt werden. Mitglieder der Seite können Einträge verfassen oder interessante Beiträge von anderen Usern finden.

**Dienstanbieter**

Beiträge werden in einer Datenbank gespeichert.
Der Dienstanbieter verwaltet die Informationen über Nutzer.
