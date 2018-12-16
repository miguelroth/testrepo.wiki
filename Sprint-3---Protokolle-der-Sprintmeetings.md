Im Sprint 3 werden die Aufgabe aus User Story 3 bearbeitet: 

## Datum:

15.05.2018

## Besprochene Punkte:

* Zeitplan und Aufgaben des 3. Sprints besprochen
* Aufgaben Verteilung

### Zwischenstand der Aufgaben

* Recherche zur Programmierung und Anschluss des LCD Moduls
* noch keine Programmieraufgaben durchgeführt


### weitere Aufgaben

* Recherche für weitere externe Komponenten (Lautsprecher..)





## Datum:

31.05.2018

## Besprochene Punkte:

* Verwerfen der Idee von der Benutzung externer Komponenten (Lautsprecher...)
* Probleme in der Textausgabe auf dem LC-Display: längere Texte haben sich unkontrolliert in oberer, als auch unterer Zeile ausgebreitet. Lösung: nur noch kurze Texte und eine Zeile

### Zwischenstand der Aufgaben

* Recherche zur Ansteuerung des Displays abgeschlossen und Aufgabe der Ansteuerung des Displays erfüllt. Somit 1. Aufgabe zum ersten Zielkriterium von User Story 3 erledigt
* Anschluss und Verkabelung Display mit Arduino erledigt

### weitere Aufgaben

* Zielsetzung und Kriterien von User Story 3 anpassen: Quellcode zur LCD Ansteuerung im Hinblick auf Komplexität anpassen, damit "Kompatibilität" zwischen den einzelnen Codes gewährleistet wird. Das Zusammenfügen des Kinematik Quellcodes (User Story 1), des Quellcodes zur LCD Ansteuerung (User Story 3) und des RFID Quellcodes (User Story 2) zu einem gesamten Code soll zum Schluss so einfach wie möglich sein!


## Datum:

03.06.2018

## Besprochene Punkte:

* Überschenidung der gesetzen Pins für das LCD mit denen der Motoransteuerung, sodass die der LCD auf andere digitale Pin verschoben werden mussten (Motoren benötigen PWM Pins)
* Diskussion über die Zusammenführung der Quellcodes aus allen 3 User Storys.
* Umsetzung Zielkriterium 4 (User Story 3) : statt Pfiffton und Lautsprecher, haben wir uns nun auf eine einfache LED zur Anzeige des fertigen Tees geeinigt
* Probleme: beim Testlauf des Kinematik+ Display Quellcodes zusammen mit dem Arduino ist einer unserer Schrittmotoren warm geworden und stehen geblieben. Für dieses Problem haben wir noch keine Lösung. 


### Zwischenstand der Aufgaben

* Optimierung des Codes zur Displayausgabe und Erhöhung der Lesbarkeit
* Zusammenfügen des Kinematik Quellcodes mit dem Code zur Displayansteuerung erledigt
* Zusammenbau Arduino mit 2 Schrittmotoren und Display mithilfe BreadBoard und Anpassung der Pins im Code

### weitere Aufgaben
bis Di. 05.06.2018

* Recherche zur Umsetzung von Zielkriterium 3 (Timer, und Ausgabe auf dem Display) 
* Integration einer permanent leuchtenden LED zur Beleuchtung des Automaten (später für Fotowiderstand relevant)
* Integration einer weiteren LED (vorrübergehend) anstatt des Pfiff Tons.
* Konstruktion weiterer Hardware-Baugruppen
* Hinweise auf Display ausgeben, sobald Tee fertig ist bzw. Kinematik den Teebeutel herausgenommen hat

## Datum:

05.06.2018

## Besprochene Punkte:

* "LED1" für permanente Maschinenbeleuchtung dem Code hinzugefügt
*  weitere Displayanzeige: "Tee fertig" wurde ergänzt
* "LED2" zur Anzeige dass der Tee fertig ist wurde hinzugefügt
* Countdown_Funktion eingefügt

### Zwischenstand der Aufgaben

* alle Aufgaben aus Sprint 3 zur User Story 3 implementiert

### weitere Aufgaben

* (für kommenden Sprint am 12.06.18, Umsetzung User Story 2)                                                                                                
Verknüfung des Kinemmatik-Codes mit dem des Fotowiderstandes, damit der Automat dann startet, wenn die Tasse hingestellt wurde.


