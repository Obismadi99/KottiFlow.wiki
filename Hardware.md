* Raspberry Pi 3: Wird für die Kommunikation zwischen den verschiedenen Radfahrerampeln und der Animationsanzeige verwendet
 * 32x32 LED Powermatrix (https://www.digikey.de/de/products/detail/adafruit-industries-llc/2026/7035028)
 * 64x32 LED Powermatrix (https://www.digikey.de/de/products/detail/adafruit-industries-llc/2277/7035035)
* Adafruit RGB-Matrix HAT Board : Dient als Schnittstelle für die Kommunikation zwischen Raspberry Pi's und den LED-Matrizen

Die GPIO-Pins ermöglichen es dem Raspberry Pi, die Außenwelt zu steuern und zu überwachen, indem er mit elektronischen Schaltungen verbunden wird. Der Pi ist in der Lage, LEDs zu steuern, sie ein- oder auszuschalten, Motoren zu betreiben und viele andere Dinge. Er kann auch erkennen, ob ein Schalter gedrückt wurde, die Temperatur und das Licht. Das bedeutet, dass wir über diese Pins die funktionalen Fähigkeiten des Pi weiter ausbauen können, indem wir Hardwarekomponenten wie LED-Matrizen oder Sensoren hinzufügen, um Funktionen zu erkennen oder anzuzeigen.

![GPIO-Pinout-1](https://user-images.githubusercontent.com/107621070/184497165-aa3d0cdd-19d7-4709-af1f-4e13525617bd.png)

## Montage des Adafruit-Boards an den Pi

Schritt 1: Verlöten des Heads des Adafruit RGB-Matrix HAT Boards.Erst sollen die Drei schwarzen Heads gelötet werden.<br>
<img width="386" alt="Screenshot 2022-08-13 at 16 08 44" src="https://user-images.githubusercontent.com/107621070/184497866-52dcd97c-496c-40fe-9ad1-c65af3a37bdc.png">


<br><br>
Schritt 2: HAT Board in Raspberry Pi stecken <br>
Der Pi erst ausschalten und die Stromversorgung entfernen, danach soll den HAT gesteckt werden so dass alle 2x20 Pins in den GPIO-Header gehen.<br>
<img width="383" alt="Screenshot 2022-08-13 at 16 11 13" src="https://user-images.githubusercontent.com/107621070/184497934-45099d22-ce6e-4943-a915-64f6f1b22c7a.png">
<br><br>

Schritt 3: Das Matrix-Stromkabel an die Terminal Block anschließen <br>
Das RGB-Matrix wurde mit einem rot-schwarzen Netzkabel geliefert. Erst die Klemmenblöcke abschrauben und dann das rote Kabel in die + Seite und das schwarze Kabel in die - Seite stecken.<br>

<img width="385" alt="Screenshot 2022-08-13 at 16 11 48" src="https://user-images.githubusercontent.com/107621070/184497945-a60ddba1-2631-485f-ad35-0d0756c5dcec.png">
<br><br>

Schritt 4: Das RGB-Matrix-Datenkabel an IDC anschließen <br>
Ein Ende des Kabel mit der INPUT-Seite der Matrix anschließen und das andere Ende mit der IDC-Buchse am HAT.
<br>
<img width="381" alt="Screenshot 2022-08-13 at 16 12 04" src="https://user-images.githubusercontent.com/107621070/184497957-b756046e-50b5-431f-bc6e-8d67d751d9a8.png">

<img width="383" alt="Screenshot 2022-08-13 at 16 12 20" src="https://user-images.githubusercontent.com/107621070/184497964-ffbb6e87-b1dc-46be-8548-cf2a971b90b6.png">
<br><br>
Schritt 5: Die  5V Gleichstromversorgung für die Matrix anschließen <br>
Das 5V Kabel in die HAT stecken. Dadurch wird die grüne LED eingeschaltet, aber auf der Matrix wird noch nichts angezeigt, da keine Software noch läuft.
<br>
<img width="384" alt="Screenshot 2022-08-13 at 16 12 33" src="https://user-images.githubusercontent.com/107621070/184497971-6d969c2f-9364-4eb2-a786-e391f06e5f8e.png">

## Ampelsteuersignalgeber

Mit dem ESP8266MOD soll ein Ampelsimulator realisiert werden. Der ESP-Server sendet rote, gelbe und grüne Signale an den Raspi-Client über opensoundcontrol (UDP).

### Voreinstellungen (Preferences)

Am oberen Bildschirmrand den Reiter öffnen, der zu den Voreinstellungen(Preferences) führt. Je nach Arduinoversion variiert der Weg möglicherweise etwas.
Diesen Link wie im Bild unten gezeigt einfügen. http://arduino.esp8266.com/stable/package_esp8266com_index.json

<img width="384" alt="Screenshot 2022-08-13 at 16 12 33" src="https://raw.githubusercontent.com/Sarapedia/werkstatt/master/Mikrocontroller_einrichten/Images/wemos1.jpg">

-----
### Boardmanager 

Am oberen Bildschirmrand nach dem Boardmanager suchen und ESP8266 installieren

<img width="384" alt="Screenshot 2022-08-13 at 16 12 33" src="https://raw.githubusercontent.com/Sarapedia/werkstatt/master/Mikrocontroller_einrichten/Images/wemos3.jpg">

-----

### Board auswählen


<img width="384" alt="Screenshot 2022-08-13 at 16 12 33" src="https://raw.githubusercontent.com/Sarapedia/werkstatt/master/Mikrocontroller_einrichten/Images/wemos2.jpg">
-----

## Treibertest

1. Mikrocontroller mit PC verkabeln
2. Am oberen Bildschirmrand den Reiter "Werkzeuge" --> "Port" öffnen
3. Verändern sich die Einträge in der angezeigten Portliste, wenn man das Kabel rauszieht?

Ja: Gratulation der Treiber ist schon vorinstalliert

Nein: Mit einem anderen USB Kabel testen. Ist das verwendete USB Kabel ein Datenkabel oder nur ein Ladekabel? Wenn es ein Datenkabel ist hilft die Treiberinstallation. 

### Treiberinstallation

https://sparks.gogo.co.nz/ch340.html

## Esp Server Ampelsimulator
Jetzt müssen die Signale gesendet werden, leider hat das Senden der Boolean (rot, orange und grün) mit dem ESP Server nicht funktioniert. Es wurde versucht, die booleschen Werte mit server.send(,,) zu senden, aber wurden sehr viel Fehlermeldungen angezeigt,,

```
no matching function for call to 'esp8266webserver::ESP8266WebServerTemplate<WiFiServer>::send(bool&, const char [5], bool&)' 
```

```
void loop(void) {
  server.handleClient();
  bool red = true;
  bool orange = false;
  bool green = false;
  // TODO
  // The three signals have to be sent
  
  delay(1000);
  red = false;
  orange = true;
  green = false;
  // TODO
  // The three signals have to be sent
  
  delay(300);
  red = false;
  orange = false;
  green = true;
  // TODO
  // The three signals have to be sent
  
  delay(1000);
  red = false;
  orange = true;
  green = false;
  // TODO
  // The three signals have to be sent
  
  delay(300);
  
}
```

<br><br><br>
Mahmoud