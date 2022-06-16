KottiFlow ist ein Grüne-Welle-Assistent für Fahrräder. Das Ziel ist eine Unterstützung der Fahrradfahrer durch
Er visualisiert die Restzeit der aktuellen Ampelphase und unterstützt dabei das richtige Tempo zu finden, um bei Grün über die nächste Ampel zu fahren.


<img width="737" alt="KottiFlow" src="https://user-images.githubusercontent.com/107621070/174057782-e810d8c9-3013-4d28-882b-a8c0e18f9d2b.png">

Dieses Dokument dient primär der technischen Dokumentation.

Komponenten

KottiFlow

Die wohl offensichtlichste Komponente zur Anzeige des Ampelstatus. Eine genaue Beschreibung der Komponenten und die Dokumentation zum Nachbauen befindet sich [hier](https://github.com/bCyberGmbH/leezenflow-doku/blob/main/case.md).

RSU (Road Side Unit)

Für den Prototyp haben wir mit einem Gerät von Swarco gearbeitet. Die RSU wird in der Regel für die "Vehicle-to-everything" Kommunikation eingesetzt. Zum Beispiel kann damit die Ampelphase an (dafür ausgerüstete) Autos übertragen werden. Für das Projekt Leezenflow verwenden wir 2 RSU Geräte. Einen Sender mit Kabelverbindung zum Ampelsteuergerät und einen Empfänger am Leezenflow. Eine RSU kann mit einem LAN-Kabel betrieben werden, da diese per Power-over-Ethernet (PoE) mit Strom versorgt wird.

Ampelsteuergerät

Dem Steuergerät der Ampel wurde ein spezielles Prognose-Modul (Software) hinzugefügt, welches per [MQTT](https://de.wikipedia.org/wiki/MQTT) die Ampelphasen an die Sender RSU übermittelt. Diese Software muss vom Ampelhersteller implementiert werden.

Fahrrad-Ampel

An der Ampel selbst ist keinerlei Änderung nötig. Diese wird weiterhin vom Ampelsteuergerät geregelt. Leezenflow hat keinen Rückkanal und dient nur der Visualisierung der Schaltzeiten dieser Ampel.






Field Guide

In diesem Dokument finden sich hilfreiche Tipps für den Umgang mit Problemen im Live-Betrieb.

WiFi Zugriff am Gerät

Leezenflow verbindet sich zu einem vordefiniertem Wartungs-Netzwerk. Dieses kann man z.B. per Handy Hotspot oder geteilter Verbindung vom Laptop erstellen. Nutzt man die richtigen Zugangsdaten (SSID und Passwort) sollte sich Leezenflow nach einer kurzen Zeit automatisch verbinden. Es ist der bCyber SSH "Wartungskey" hinterlegt. Man kann also z.B. mit ssh -i .ssh/bcyber pi@LEEZENFLOWIP eine Verbindung herstellen. Ansprechpartner für Zugangsdaten ist [bCyber](https://www.bcyber.de/).

Leezenflow Service

Der Python Code läuft als system.d Service und kann mit den folgenden Befehlen gesteuert werden:

Leezenflow stoppen: sudo service leezenflow stop
Leezenflow starten: sudo service leezenflow start
Leezenflow neustarten: sudo service leezenflow restart
Leezenflow Status: sudo service leezenflow status

Außerdem kann die Ausgabe vom Log mit: journalctl -u leezenflow angezeigt werden. Mit journalctl -u leezenflow -f bleibt die Ausgabe offen und streamt alle neuen Logs.

Leezenflow Zeitplan

Mit dem Programm at kann man Leezenflow Zeitgesteuert an und ausschalten. Das Vorgehen dabei ist wie folgt:

Als Root User (sudo su)
at -M 12:00 30.06.2021 eingeben. Der Flag -M verhindert, dass bei der Ausführung versucht wird eine E-Mail zu senden! Also benutzen!

Dann bekommt man eine Eingabeaufforderung, erkennbar an dem at> im Promt. Hier kann nun der Befehl, z.B. service leezenflow stop, eingegeben werden, diesen mit Enter bestätigen und dann mit Strg + d den Prompt beenden. Danach erscheint eine Bestätigung wie job JOBNUMMER JOBDATUM als Bestätigung, dass der Befehl geklappt hat.

Mit atq kann man sich eingerichtete Jobs anschauen.

Mit at -c JOBNUMMER kann man sich den genauen Inhalt des Jobs anschauen. Der Befehl ist in einem Script gewrappt. Also nicht von der langen Ausgabe beirren lassen 😉

Mit at -d JOBNUMMER kann man einen Job löschen.

Weitere Informationen findet man auch in der at Dokumentation: https://linux.die.net/man/1/at

Netzwerk Zugriff im Steuergerät-Kasten

Das Netzwerk im Steuergerät hat eine direkte Verbindung in das städtische Netzwerk. Man könnte somit z.B. aus Versehen auf andere Geräte zugreifen. Eine einfache Möglichkeit das zu verhindern ist es, den Laptop nicht in den vorhanden Switch einzustecken, sondern das vorhandene Kabel zwischen Switch und PoE-Injector abzustecken und mit einem RJ45 zu RJ45 Adapter zu arbeiten. So, dass man physikalisch nur eine Verbindung zum PoE-Injector und der Sender-RSU hat.

Kein Empfang

Ein Problem (z.B. nach einem Stromausfall) kann sein, dass die rsu.conf-Datei auf dem Empfänger "zurückgesetzt" wurde.

Projektpartner:
FixMyCity <img width="376" alt="FixMyCity" src="https://user-images.githubusercontent.com/107621070/174059121-7e2bda84-c471-4577-b820-f37d41d25fdf.png">

Radbahn <img width="66" alt="Screenshot 2022-06-16 at 13 20 27" src="https://user-images.githubusercontent.com/107621070/174059287-f7ba5345-3512-4e2c-8be9-8e3d6cdb2fae.png">


Berliner Hochschule für Technik Berlin (BHT) (Gehäuse)
<img width="314" alt="Screenshot 2022-06-16 at 13 20 53" src="https://user-images.githubusercontent.com/107621070/174059365-017cfee6-2af3-40f6-8856-b893fc73f9e2.png">


BVG <img width="134" alt="Screenshot 2022-06-16 at 13 21 19" src="https://user-images.githubusercontent.com/107621070/174059430-89a974ac-ae06-49aa-b608-77bb1a15b334.png">


