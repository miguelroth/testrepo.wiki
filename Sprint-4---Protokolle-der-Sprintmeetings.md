## Datum:

12.06.2018

## Besprochene Punkte:
* Verkabelung und Pinbelegung
* Integration des Fotowiderstandes 
* Visualisisierung der Helligkeitswerte und Parameter durch LED


### Zwischenstand der Aufgaben

* Verkabelung und Pinbelegung des Fotowiderstandes abgeschlossen
* passende Werte mittels seriellem Monitor gefunden und im Programm angepasst
* Integration einer LED, die aufleuchtet, wenn die Helligkeit zu niedrig ist, also die Tasse steht. 

### weitere Aufgaben

* Integration in den "Maincode" 
* Variablen Definition und Initialisierung der folgenden Schritte, wenn die Tasse erkannt wurde. 



## Datum:

14.06.2018

## Besprochene Punkte:
* Diskussion über mögliche Bug- und Feature-Reports
* Integration des Quellcodes zum Fotowiderstand in den Maincode vorerst verschoben
* Priorität: Entwicklung und Ausarbeitung eines Codes zum Auslesen der RFID-Chips (bzw. zu den Zielkriterien 2-4 der User-Story 2)


### Zwischenstand der Aufgaben

* Code zum Lesen von RFID-Chips entwickelt und fertiggestellt
* Ziehzeit t wird beim Lesen der RFID-Chips erfolgreich erkannt und verarbeitet bzw. auf dem seriellen Monitor ausgegeben
* Einigung auf zwei baugleiche RFID-Chips aus dem Funduino-Kit für unser Projekt, beiden Chips wurde je eine Ziehzeit zugewiesen (2min und 4min)
* Wird kein RFID-Chip erkannt bzw. nicht zum Auslesen an den Empfänger gehalten, fährt das Programm mit einer "Standard-Ziehzeit" von t=3min fort

### weitere Aufgaben

* Integration des RFID-Codes in den Maincode
* Integration des Fotowiderstand-Codes in den Maincode
* LCD-Ausgabe der Ziehzeit im Programmablauf integrieren
* Recherche zu Funktionen: Wie lassen sich einzelne Code-Blöcke als Funktion definieren?
* Auswahl geeigneter Code-Blöcke im Maincode 
* Recherche und Vorbereitungen für die Anleitung
* Fertigstellen der Hardware aus Lego Technic


## Datum:

21.06.2018

## Besprochene Punkte:
* Testcode zum Fotowiderstand wurde geschrieben
* Recherche zur RFID-Auslesung


### Zwischenstand der Aufgaben

* vorläufiger RFID-Code zum Auslesen von UIDs funktioniert (mit Ausgabe auf seriellem Monitor)
* Ausgabe der Helligkeitswerte auf dem seriellen Monitor

### weitere Aufgaben

* Integration eines Piezo-Speakers (anstatt der ursprünglichen LED), damit dem Nutzer signalisiert wird, dass sein Tee fertig ist
* Integration der RFID-Funktionen in den Maincode




## Datum:

24.06.2018

## Besprochene Punkte:

* Piezo Speaker programmieren und implementieren
* Integration des RFID-Codes in den Maincode
* Funktionsimplementierung des Fotowiderstandes in den Maincode


### Zwischenstand der Aufgaben

* Piezo Speaker wurde programmiert und implementiert im Maincode
* Das Programm kann jetzt nach Auslesen eines RFID-Tags die entsprechenden Ziehzeiten für den weiteren Programmablauf übernehmen
* Weiterhin ist es gelungen, das Programm eine Standardziehzeit ausführen zu lassen, falls garkein Tag ausgelesen wird
* Maincode (ohne definierte Funktionen) ist fertiggestellt

### weitere Aufgaben

* Fertigstellen der Hardware


## Datum:

26.06.2018

## Besprochene Punkte:
* Organisation: Ablauf des Videos als Ergänzung zur Anleitung
* Anleitung 
* Feinschliff Maincode
* Mergen in Master


### Zwischenstand der Aufgaben

* Verzögerung von 5 Skunden bei Schleifenabbruch der Teeerkennung ergänzt 
* weitere Anpassungen im Code, bzgl: Motorparameter und Lichtwiderstand
* Mergen in den Master-Branch
* Aufnahme des Videos
* Schreiben und Abschließen der Anleitung
* Hardware fertiggestellt

### weitere Aufgaben

* Video schneiden und hochladen


## Datum:

05.07.2018

## Besprochene Punkte:
* dokumentieren der Funktionen (Aufteilung auf Gruppenmitglieder)
* Aufteilung Projektschema
* Überarbeitung Wiki


### Zwischenstand der Aufgaben

* In der Anleitung fehlt nur noch eine Userstory
* Ein Featurereport ist schon hochgeladen
* dev2 mit master gemerged.

### weitere Aufgaben

* Bugreports schreiben.
* Projektschema fertigen.
* dokumentierte Funktionen in Maincode einarbeiten.
* Video hochladen.
* Anleitung hochladen.
* Finale Überarbeitung Wiki.






