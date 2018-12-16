Die folgenden Aufgaben sollen im vierten Sprint bearbeitet werden:           
                                                                                                                                                      Unser gemeinsames Ziel für Sprint 4: Umsetzung von User Story 2

Aufgaben für alle: 

* Recherche RFID und dessen Programmierung
* Recherche Fotowiderstand und dessen Programmierung
* Implementierung aller neuen Funktionen in den Maincode
* Video mit fertiger Hardware bzw. Software drehen
* Anleitung fertigstellen
* Jeder soll seinen Bugreport/ Featurereport schreiben
* Jeder soll 2 Funktionen dokumentieren
* Fertigstellung der Projektmappe

Gruppenmitglied 1:(Künnemann, Christian)

* Schreiben eines RFID-Test-Codes zur Auslesung einzelner UIDs von RFID Chips. Diese UIDs werden später im Maincode integriert und mit der jeweils abgelesenen UID verglichen. (Ausgabe der UIDs auf dem Seriellen Monitor.)
* Standardbrühzeit "t" von 2,5 Minuten im Timer einstellen, falls nach einer Minute kein RFID-Tag erkannt wird.
* Funktion, die überprüft ob die gelesene UID mit einer der vorgegebenen UIDs der Teesorten übereinstimmt.
* Motorparameter auf die entgültige Hardware anpassen.
* Finales Projektschema erstellen. (Hardware)



Gruppenmitglied 2: (Ramón Roth, Miguel)

* Recherche zu optimalen Brühzeiten.
* Schreiben eines RFID-Test-Codes zur Auslesung einzelner UIDs von RFID Chips. Diese UIDs werden später im Maincode integriert und mit der jeweils gelesenen UID verglichen. (Ausgabe der UIDs auf dem Seriellen Monitor.)
* Sobald eine bekannte UID erkannt wird wartet das Programm nicht mehr eine Minute sondern nur noch weitere 5 Sekunden. So entstehen keine unnötigen Wartezeiten. Der User hat trotzdem noch ausreichend Zeit um seine Hand vom RFID-Leser zu entfernen bevor der Kranarm sich bewegt.
* Verändern der Brühzeit "t" für den Timer wenn ein RFID-Tag erkannt wird. 
* Finales Projektschema erstellen. (Code-Schema)


Gruppenmitglied 3: (Reckeweg, Marco)

* Integration des Fotowiderstandes in den Code und praktischer Aufbau inkl. Verkabelung. 
* Bspw. wenn Tasse den Widerstand abdeckt und somit dessen Widerstand maximal ist, soll der weitere Durchlauf im Code initiiert werden. (Ausgabe "Teebeutel einhängen" und Start des Programms in Abhängigkeit der auf dem RFID Tag gespeicherten Zeit)
* Implementierung des Lautsprechers (Piezo Speaker) der 3 kurze laute Töne (f=2000Hz, Dauer: 0,75 sek, Pause 1,00 sek) ausgibt.
* Code zur Auslesung des Wertebereichs des Fotowiderstands, um damit die passenden Widerstandswerte im Maincode zu implementieren. (Wertablesungen werden auf dem Serielen Monitor ausgegeben.)