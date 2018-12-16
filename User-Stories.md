## User Story 1 (Künnemann, Christian)

Ich  als  Teeliebhaber  und  zugleich  fauler  Mensch  möchte  die  Teezubereitung  einem  Automaten  überlassen,  damit  mir  Arbeit  abgenommen  wird  und  gleichzeitig  die  Ziehzeit  exakt  eingehalten  wird.

### Zielkriterien

1. Teebeutel absenken

2. Ziehzeit abwarten

3. Teebeutel herausziehen und beiseite legen

4. In die Ausgangsposition zurückfahren

## User Story 2 (Ramón Roth, Miguel)

Da ich als Nutzer nicht nur eine sondern mehrere Teesorte trinken will möchte ich, dass der Teeautomat eigenständig die Teesorte erkennen kann die in den Automat eingelegt wird. Dies soll geschehen, damit die verschiedenen idealen Brühzeiten von verschiedenen Teesorten eingehalten werden ohne das ich als Nutzer weitere Aktionen oder Eingaben tätigen muss. 

### Zielkriterien

1. Damit überhaupt die RFID Erkennung anfängt soll der Automat erkennen können ob eine Tasse hingestellt wurde. Dies wird möglich, indem ein Lichtwiderstand in die Ablagefläche der Tasse eingebaut wird. Sobald der Widerstand abgedeckt ist wird Signalisiert, dass der nächste Befehl im Code verarbeitet werden soll.

2. Ein RFID-Leser muss installiert werden, der einzelne RFID-Chips abliest, die an den Teebeuteln angebracht sind. Damit jeder RFID-Chip eine dazugehörige Brühzeit hat muss es ein Code geben der RFID-UIDS liest. Damit kann der Developer einem bestimmten RFID-Chip eine gewünschte Brühzeit im Maincode zuteilen. Dieser Modus wird nicht vom Endnutzer aufgerufen.

3. Wenn nach dem Abstellen der Tasse ein RFID-Chip am Teebeutel erkannt wird, soll die dazugehörige Brühzeit durchgeführt werden.

4. Wenn nach einer bestimmten Zeit kein RFID-Chip an dem Teebeutel erkannt wurde, soll der Automat eine vorgegebene "Standard-Brühzeit" durchziehen lassen. Dies dient dazu, dass auch Teebeutel ohne RFID-Chip verwendet werden können.

 



## User Story 3 (Reckeweg, Marco)

Um die Benutzerfreundlichkeit des Teeautomaten zu erhöhen möchte ich einen Display zum Anzeigen von Bedienhinweisen installieren und durch Lautsprecher und LED’s dem Nutzer über den aktuellen Status informieren. 

### Zielkriterien:

1.	Anweisung über Display geben: (Start: Angabe, wenn Maschine an ist, was zu erst zu tun ist:  "Bitte Tasse     
        hinstellen", "Teebeutel einklemmen", "Knopf zum Start des Programms drücken", ENDE: "Ihr Tee ist nun fertig") 

2.	Nachdem Start-Knopf gedrückt wurde soll eine LED angehen und solange leuchten, bis Tee aufgebrüht ist. (evtl. 
        +Zeit x)

3.	Rest Zeit anzeigen und auf dem Display anzeigen 

4.	Pfiff-Ton nach Ziehzeit Ende