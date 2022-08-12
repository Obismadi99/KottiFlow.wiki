KottiFlow ist ein Grüne-Welle-Assistent für Fahrräder. Das Ziel ist eine Unterstützung der Fahrradfahrer durch Anzeigen der Ampelphase, damit das Fahrtempo vom Fahrradfahrer angepasst werden kann.

KottiFlow ist ein Projekt, das darauf abzielt, Fahrradfahrern in der Nähe des U-Bahnhofs Kottbusser Tor in Berlin Informationen über die Fahrradampeln zur Verfügung zu stellen. Dazu werden LED-Bildschirme installiert, die Informationen von den Fahrradampeln empfangen und Animationen anzeigen, die darauf hinweisen, dass die Radfahrer schneller fahren sollten, um die grüne Ampel zu erwischen, oder dass sie langsamer fahren sollten, da sie nicht genug Zeit haben, um eine grüne Ampel zu erwischen.<br/>
Hier sieht man einen Ausschnitt der Karte und die Stellen, an denen diese LED-Bildschirme angebracht werden sollen:

<img width="737" alt="KottiFlow" src="https://user-images.githubusercontent.com/107621070/174057782-e810d8c9-3013-4d28-882b-a8c0e18f9d2b.png">


##  Komponenten
Die für dieses Projekt benötigte Hardwarekomponenten werden hier aufgelistet:
* 3x Raspberry Pi 3
* 32x32 LED Powermatrix
* 64x32 LED Powermatrix
* 3x Adruino-Board


Die Raspberry Pi-Platinen sind für die Übertragung und den Empfang des Ampelsignals untereinander gedacht. Die Adruino-Platinen werden als Schnittstelle zwischen den LED-Matrizen und den Raspberry Pi-Platinen auf den Raspberry Pi montiert. Die Stromversorgung muss noch mit den Projektpartnern abgestimmt werden. <br/>
Hier kann man das Blockdiagramm finden, das die verschiedenen Module verbindet:

<img width="561" alt="Screenshot 2022-06-20 at 10 18 53" src="https://user-images.githubusercontent.com/107621070/174557306-728b0939-9bce-4b13-a20e-831957320059.png">


## Implementation
Was die Implementierung betrifft, so werden die Adruino-Platinen auf die Raspberry Pi-Platinen gelötet, was die Kommunikation zwischen den Pi's und den LED-Matrizen ermöglicht. Über das Kommunikationskonzept und die Funktionalität muss noch entschieden werden, aber durch die Verwendung der GPIO-Pins wird es relativ einfach sein, einen Kommunikationskanal zwischen den Pi's herzustellen. Sobald die Kommunikation hergestellt ist, kann man berechnen, wie viel Zeit verbleibt, bis die Ampel grün oder rot wird, und die entsprechende Animation auf den LED-Displays anzeigen. 
Das Grafikteam hat sich verschiedene Modelle für die Animationen ausgedacht, die auf den LED-Anzeigen dargestellt werden sollen.<br/>
Hier sind die drei Modelle: <br/> <br/>
<img width="819" alt="ampel" src="https://user-images.githubusercontent.com/107621070/184425679-31ff809b-3c15-42b7-9d8b-a23d123615db.png">
<br/>
Weitere Informationen über die Gestaltung der Animationen sind in der Rubrik Grafik & Design zu finden.

Projektpartner: <br>
Für die Durchführung dieses Projekts hat die TU Berlin mit mehreren Einrichtungen zusammengearbeitet, um diese Aufgabe zu erfüllen:


[<img width="70" height="120 120" alt="Screenshot 2022-06-16 at 13 30 30" src="https://user-images.githubusercontent.com/107621070/174060790-d9e71d79-9389-4c0c-9272-6a89a32dda01.png">](https://www.fixmycity.de)    [<img width="70" height="120" alt="Screenshot 2022-06-16 at 13 23 11" src="https://user-images.githubusercontent.com/107621070/174059941-b43acfea-c277-42dd-ae67-764d6a949d9a.png">](https://radbahn.berlin/de)    [<img width="120" height="120" alt="Screenshot 2022-06-16 at 13 27 14" src="https://user-images.githubusercontent.com/107621070/174060289-97034880-98d3-45f0-a3d2-32935a4fa7de.png">](https://www.bht-berlin.de)        [<img width="90" height="120" alt="Screenshot 2022-06-16 at 13 31 59" src="https://user-images.githubusercontent.com/107621070/174060993-bcc7e749-0de9-486d-b3cb-b15c1ab6a82e.png">](https://www.bvg.de/de)


