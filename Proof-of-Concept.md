# Die Verwendung von Google Calendar API zur Realisierung unseres Projekts

Mit der Google Calendar API können wir auf den Kalender der Nutzer zugreifen. Das ermöglicht uns eine übersichtliche Anwendung zur erstellen mit der die User sich untereinander zeitgezielt zum Zocken verabreden können. 

Was Google Calendar API ist können sie in unserem Wiki nachlesen.
[HIER](https://github.com/Revanjin/WBA2SS17ThuerlingKrennLoehner/wiki/Analyse-ausgew%C3%A4hlter-Web-Services).

Die API bietet uns somit die Möglichkeit den User darauf hinzuweisen, welche Spieler für sie in Frage kommen könnte. Durch einen kleinen algorythmus, der auslesen kann wann ein Spieler Zeit hat und wann man selbst Zeit hat,  kann das System gegebenenfalls auch diese Daten filtern.

Im Erfolgsfall wird dem Nutzer eine gefilterte liste die sich zusammenstellt aus allen Lobbys, ebenfalls erstellt von Nutzern, ausgeben auf Basis seiner eigenen Spezifikationen. Lobby-information müssen also allen Nutzen zur Verfügung stehen.

Misserfolge bestehen an der Anbindung von API's von Drittanbietern. Um die Kommunikation zwichen Usern zu vereinfachen sollen durch einbinding von ID's anderer Netzwerke, eine eindeutige vernetzung von unseren Usern und ihrer Accounts stattfinden. Sollte dies nicht umsetzbar sein. Wird versucht werden Nur Temporäre Accounts zur verfügung zustellen für jeden Post individuell, diese sollen mit Ablaufen des Posts wieder frei werden. Diese würde die Kommunikation zwichen Usern erschweren. 

Alternativ existiert also nur der Post und User bekommen die Möglichkeit alternative ID's individuell hinzuzufügen, ohne prüfung beim Drittanbieter auf einmaligkeit.
***
