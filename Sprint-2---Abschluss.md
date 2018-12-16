### Projektstatus, aktuelle Revision: ef35c9ec54bd90690a145334848325756cc68341

* Alle vier Zielkriterien der User Story 1 sowie die daraus generierten Aufgaben wurden im Kinematik Quellcode implementiert. 
* Dieser ist auch kompilierbar und mit dem Arduino ausführbar, daher wurde der Code in den Masterbranch verschoben. 

### Status der Aufgaben:

* Festlegung auf zwei Schrittmotoren des Modells 28BYJ-48 (einer enthalten im Funduino-Kit). Da dieser Schrittmotor unsere Anforderung hinreichend erfüllt, müssen keine anderen Motoren (wie z.B. Gleichstrommotoren) extra angeschafft werden. (alle)
* Einbindung von Legomotoren ist zu zeitaufwändig. Aus diesem Grund und weil die Schrittmotoren gut für dieses Projekt geeignet sind werden die Legomotoren jetzt vernachlässigt. (Künnemann)
* Erste Ansätze zum Projektschema sind Konzipiert aber finale Umsetzung ist noch nicht erfolgt. Dazu gehört eine Technische Zeichnung mit 3 Ansichten, eine bildliche Darstellung des Arduino Pin-layouts und eine Schematische Darstellung des Ablaufs der Befehle im Code. (Ramón Roth)
* Die ersten (zu diesem Zeitpunkt relevanten) Baugruppen der Lego- und Arduinohardware wurden gebaut um den Code auf Anwendbarkeit zu prüfen. (alle)
* Das Grundgerüst des Kinematikcodes ist fertig. (Ramón Roth)
* Eine Stoppfunktion  ist im Loop integriert worden, damit das Programm jedes mal initialisiert werden muss bevor es läuft. (Reckeweg)
* Ebenso ist es gelungen zwei Schrittmotoren anzusteuern. (Ramón Roth)
* Die entgültige Reihenfolge der einzelnen Motoransteuerungsbefehle wurde im Kinematikcode implementiert. Eine Anzahl der Umdrehungen (bzw. Steps) für die einzelnen Schrittmotoren sowie die Delays zwischen den Ansteuerungsbefehlen wurden vorläufig abgeschätzt. Diese werden später noch angepasst. (Künnemann)
* Die Schrittmotoren werden von einer externen 5V 1A Stromquelle angetrieben statt mit dem Arduino. Damit wird die zusätzliche Leistung bereitgestellt, die für dieses Projekt nötig ist. (Reckeweg)

### Neue Aufgaben:

* Projektschema muss weiter ausgearbeitet werden, da Projektfortschritt noch nicht ausreichend für ein entgültiges Projektschema
* Weitere Hardwarebaugruppen konstruieren und mit bestehenden Baugruppen zusammenfügen, aktuell auf Grund anderer   Prioritäten im Bereich des Programmierens verschoben.

### Status der Zielkriterien:

### User Story 1
* Zielkriterium 1: erfüllt
* Zielkriterium 2: erfüllt
* Zielkriterium 3: erfüllt
* Zielkriterium 4: erfüllt

### User Story 2
* Zielkriterium 1: nicht erfüllt
* Zielkriterium 2: nicht erfüllt
* Zielkriterium 3: nicht erfüllt
* Zielkriterium 4: nicht erfüllt
 
### User Story 3
* Zielkriterium 1: nicht erfüllt
* Zielkriterium 2: nicht erfüllt
* Zielkriterium 3: nicht erfüllt
* Zielkriterium 4: nicht erfüllt