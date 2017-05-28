# Die Verwendung von Google Calendar API zur Realisierung unseres Projekts

Mit der Google Calendar API können wir auf den Kalender der Nutzer zugreifen. Das ermöglicht uns eine übersichtliche Anwendung zur erstellen mit der die User sich untereinander zeitorientiert zum Gaming verabreden können. 

Was Google Calendar API ist können sie in unserem Wiki nachlesen.
[HIER](https://github.com/Revanjin/WBA2SS17ThuerlingKrennLoehner/wiki/Analyse-ausgew%C3%A4hlter-Web-Services).

Die API bietet uns somit die Möglichkeit den User darauf hinzuweisen, welche Spieler für sie in Frage kommen könnte. Durch einen kleinen Algorythmus, der auslesen kann wann ein Spieler Zeit hat und wann man selbst Zeit hat,  kann das System gegebenenfalls auch diese Daten filtern.

## Erfolgsfall

Im Erfolgsfall wird dem Nutzer eine gefilterte liste die sich zusammenstellt aus allen Lobbys, ebenfalls erstellt von Nutzern, ausgeben auf Basis seiner eigenen Spezifikationen. Lobby-Information müssen also allen Nutzen zur Verfügung stehen.

## Exit-Kriterien

1. Sollten die Such-Kriterien des Users zu eingeschränkt seien, und keine Lobbys verfügbar sind, bekommt der User eine Fehlermeldung. Der User müsste hier selber die Suchkriterien weiter ausbreiten

2. Lobbyersteller die kein genaues Datum festlegen tauchen nur in einer Liste der kürzlich eröffneten Lobbys auf

3. Misserfolge bestehen an der Anbindung von API's von Drittanbietern. Um die Kommunikation zwischen Usern zu vereinfachen sollen durch einbindung von ID's anderer Netzwerke, eine eindeutige Vernetzung von unseren Usern und ihrer Accounts stattfinden. Sollte dies nicht umsetzbar sein. Wird versucht werden Nur Temporäre Accounts zur Verfügung zustellen für jeden Post individuell, diese sollen mit Ablaufen des Posts wieder frei werden. Diese würde die Kommunikation zwichen Usern erschweren. 

Alternativ existiert also nur der Post und User bekommen die Möglichkeit alternative ID's individuell hinzuzufügen, ohne prüfung beim Drittanbieter auf Einmaligkeit.

***

Für das Proof of concept haben wir dann noch eine Möglichkeit gefunden, dass wir die Möglichkeit auch wirklich haben dann auf die Google Calendar API zuzugreifen. Hierbei einen herzlichen Dank für das Freistellen des Scriptes von Martik Heinzel.


	 <?
	/*=============================================================
	skrGoogleKalenderLesen - Martin Heinzel - 01.05.2012
	Version: 2.0

	Beschreibung:
	Mit diesem Script werden die nächsten "X" Termine aus den Google Kalendern
	gelesen.

	Änderungen
	----------

	07.06.2012 von Version 0.1 -> 1.0

	Beschreibung:

	Erste Version des Scriptes. Geändert wurde:

	-    Es werden nun Start und Endzeit angegeben.
	-    Bei ganztägigen Terminen steht anstelle der Zeit der Text „Ganztägig“
	-    Vor dem Termin steht in eckigen Klammern der Kalender, aus dem der Termin ist.
	   Die Anzahl der angezeigten Zeichen des Kalendernamens kann eingestellt werden.

	27.11.2014 von Version 1.0 -> 2.0

	Beschreibung:

	Script wurde angepasst auf die Google Kalender API V3

	================================================================*/

	//#################################### Bitte einstellen #####################################################################

	$Client_ID            =  "123.apps.googleusercontent.com";
	$EMail                   =  "456@developer.gserviceaccount.com";
	$key_file_location   =  IPS_GetKernelDir()."scripts\\certificates\\Kalender-af58c75d630b.p12";
	$calendar_login         =    array('irgendwas@googlemail.com',
										   'schaun_wir_mal0@group.calendar.google.com');

	$message_count        = 10;                            //Anzahl der Meldungen
	$whoCounts           = 3;                             //Anzahl der dargestellten Zeichen des Kalenders

	//###########################################################################################################################


	// Variablen Deklaration --------------------------------------

	// Variablen
	//--------------

	$StartTimes       =  array();
	$EndTimes           =  array();
	$Titles              =  array();

	//-------------------------------------------------------------

	//benötigte Funktionen/Klassen
	set_include_path(IPS_GetKernelDir()."scripts\\google-api-php-client\\src");
	require_once 'google-api-php-client/autoload.php';

	//--------------------------- Main ----------------------------

	// Die Verbindung zum Kalender aufbauen
	$client = new Google_Client();
	$client->setApplicationName("Kalender");
	$service = new Google_Service_Calendar($client);
	$key = file_get_contents($key_file_location);
	$cred = new Google_Auth_AssertionCredentials($EMail, array('https://www.googleapis.com/auth/calendar'), $key);
	$client->setAssertionCredentials($cred);

	// Event lesen
	//==============

	// Die einzelnen Kalender abfragen
	foreach ($calendar_login as $Calender_ID)
	{

	// Übergeben der Daten der Suchanfrage
	$optParams = array('singleEvents'     => True,
							 'timeMin'             => (new DateTime())->format(DateTime::RFC3339),
							'orderBy'             => 'startTime',
							'maxResults'        => $message_count);

	// Die Suchanfrage ausführen
	$events = $service->events->listEvents($Calender_ID, $optParams);

		// Das Ergebnis durchsuchen
		foreach ($events->getItems() as $event)
		{
			// Auslesen der Startzeit
			If($event->getStart()->dateTime <> "")
			{
			   $Date_Time_Start      = $event->getStart()->dateTime;
			   $Date_Time_End         = $event->getEnd()->dateTime;
			}
			else
			{
				$Date_Time_Start      = $event->getStart()->date;
			   $Date_Time_End         = $event->getEnd()->date;
			}

		  $StartTimes[]     = EventTime_to_TimeStamp($Date_Time_Start);
			$EndTimes[]     = EventTime_to_TimeStamp($Date_Time_End);

			if(count($calendar_login) > 1)
			{
			   $who           = utf8_decode($event->getOrganizer()->displayName);
			   $who_substr    = substr($who, 0, $whoCounts);
				$Titles[]          = "[".$who_substr."] ".utf8_decode($event->getSummary());
			}
			else
			{
				$Titles[]          = utf8_decode($event->getSummary());
			}
		}
	}

	array_multisort($StartTimes,SORT_ASC,$Titles,$EndTimes);    //Arrays sortieren
	$count   = count($StartTimes);                                    //Anzahl der Termine

	//Max Schleifenzählers
	if($count <= $message_count){    $i = $count; }
	else                        {    $i = $message_count; }
	$sz      = 0;                                                             //Schleifenzähler

	//Terminanzeige zusammenbauen
	$event_display = "";                                        // Initialisieren der Anzeige

	while($sz < $i)
	{
		//Abfrage ganztägiger Termin
		if(Date("H:i:s",(int)$StartTimes[$sz]) === "00:00:00")
		{
			$event_display .= Date("d.m.Y",(int)$StartTimes[$sz])." ---  Ganztägig  ---   ".$Titles[$sz]."\r\n";
		}
		else
		{
			$event_display .= Date("d.m.Y H:i:s",(int)$StartTimes[$sz])." - ".Date("H:i:s",(int)$EndTimes[$sz])."   ".$Titles[$sz]."\r\n";
		}
		$sz++;
	}

	//echo $event_display;
	SetValue(CreateVariableByName($IPS_SELF, "Kalender", 3, "~TextBox"), $event_display);

	//------------------------- Main ENDE --------------------------

	//------------------------ Funktionen -------------------------

	function CreateVariableByName($id, $name, $type, $profile = "")
	{
		global $IPS_SELF;
		$vid = @IPS_GetVariableIDByName($name, $id);
		if($vid === false)
		{
			$vid = IPS_CreateVariable($type);
			IPS_SetParent($vid, $id);
			IPS_SetName($vid, $name);
			IPS_SetInfo($vid, "this variable was created by script #$IPS_SELF");
			if($profile !== "") { IPS_SetVariableCustomProfile($vid, $profile); }
		}
		return $vid;
	}

	/**
	 * Returns a timestamp of the Google event Time
	 *
	 * @param  string $eventTime The Google event Time in "2010-06-11T07:30:00.000-07:00"
	 * @return int Timestamp of the Google event Time
	 */
	function EventTime_to_TimeStamp($eventTime)
	{

			// Zerlegen der Startzeit
			if(strpos($eventTime, "T")>0)
			{
				//Datum
				$arrDate_Time     =     explode("T", $eventTime);
				$Date             =  $arrDate_Time[0];
				$arrDate         =  explode("-", $Date);
				$term_jahr     =  (int)$arrDate[0];
				$term_monat    =     (int)$arrDate[1];
				$term_tag      =  (int)$arrDate[2];

				//Uhrzeit
				$arrTime         =  explode("+", $arrDate_Time[1]);
				$Time          =  substr($arrTime[0], 0, 8);
				$arrTimeVal        =  explode(":", $Time);
				$term_Stunde   =  (int)$arrTimeVal[0];
				$term_Minute   =  (int)$arrTimeVal[1];
				$term_Sekunde  =  (int)$arrTimeVal[2];

			}
			else
			{
				//Datum
				$arrDate         =  explode("-", $eventTime);
				$term_jahr     =  (int)$arrDate[0];
				$term_monat    =     (int)$arrDate[1];
				$term_tag      =  (int)$arrDate[2];

				//Uhrzeit
				$term_Stunde   =  0;
				$term_Minute   =  0;
				$term_Sekunde  =  0;
			}

		return mktime($term_Stunde, $term_Minute, $term_Sekunde, $term_monat, $term_tag, $term_jahr);
	}

	//--------------------- Funktionen ENDE ------------------------

	?> 
