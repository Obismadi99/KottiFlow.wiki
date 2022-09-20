## Darstellung und Realisierung des Netzwerkes


Schematische Darstellung der zukünftigen Fahrradbahn inklusive der verkehrstechnisch relevanten Umgebung und den anzufertigenden Fahrradampeln mit den integrierten Computern.

![Block2_1(1)](https://user-images.githubusercontent.com/107562887/176769564-3431bb59-2ff3-43fd-9898-3903954ab60d.svg)


***

Schematische Darstellung der Netzwerkkomponenten im Blockschaltbild mit relevanter Hardware und Protokollen

![Block2_2](https://user-images.githubusercontent.com/107562887/176772022-4c5159ae-e6d6-4a32-a29d-27ab171bb6b6.svg)

Beispielhafte Hardware, die für eine prototypische Realisierung erforderlich ist.

* Reiserouter / Minirouter (https://www.amazon.de/dp/B01MY5JIJ0?ref_=cm_sw_r_cp_ud_dp_63QPTQZAZVNX6T0HXG5K)
* Kompatibles USB Modem (https://www.amazon.de/dp/B013UURTL4?ref_=cm_sw_r_cp_ud_dp_CMSS0W69VPW9YBEEX66K)
* Netzwerkswitch 2x (https://www.amazon.de/dp/B000FNFSPY?ref_=cm_sw_r_cp_ud_dp_2CKDGKCN80AXZ8C32GE9)
* Netzwerkkabel (zum Verlegen) 300 m, Auswahl aus den folgenden Produkten
  * robust/außen
    * Cat. 7a (https://www.mindfactory.de/product_info.php/300-00m-InLine-Cat--7a-Rohkabel-Verlegekabel-S-FTP-PiMF-1200MHz-Schwarz_1045433.html)
    * Cat. 6  (https://www.serverschrank24.de/danicom-cat6-utp-305m-aussenkabel-starrleiter-pe-fca.html)
  * innen/Wand
    * Cat. 7a (https://www.mindfactory.de/product_info.php/305-00m-Intellinet-Cat--7-Verlegekabel-Grau-halogenfrei-Trommel-Vollkup_1343864.html)
    * Cat. 6a (https://www.mindfactory.de/product_info.php/305-00m-Equip-Cat--6-Verlegekabel-S-FTP-ohne-Stecker-Grau-LSOH-LSZH_1197872.html)
* Keystone/Anschlussbuchse 8x (https://www.mindfactory.de/product_info.php/Digitus-Keystone-Modul-fuer-RJ45-nschluss--DN-93615-_937437.html)
* Lichtsensor digital 2x (https://www.reichelt.de/de/de/entwicklerboards-digitaler-lichtsensor-bh1750-debo-bh-1750-p224217.html?PROVID=2788&&r=1)
* Patchkabel - diverse

***

## Realisierung der Netzwerkes

Hardwareseitig:
<body>
  <div n="1">    
<p>Ziel des Netzwerkes ist es eine kabelgebundene Verbindung zwischen allen Mitgliedern unter Verwendung von mindestens Fast Ethernet (entsprechend IEEE 802.3u) zu realisieren, sodass IP-Verbindungen zur Kommunikation verwendet werden können.</p><lb/>

<p>Die Auswahl der Hardware sorgt dafür, dass ein Großteil der Komponenten Plug and Play sind und nur des gewünschten Verwendungszweckes entsprechende geringfüge Konfigurationen vorgenommen werden müssen. Die Basis stellt dabei der TP-Link TL-WR902AC dar, welcher Internet über Mobilfunk bereitstellen und als DHCP-Server, lokaler DNS-Server sowie Router fungieren kann.</p><lb/>
<p>Die Konfiguration verläuft dabei über z.B. die Weboberfläche, welche über das werksseitige WLAN-Netz erreicht werden kann. Hierbei soll der Router nach Bedarf im Router Modus konfiguriert werden, sodass das Netzwerk entsprechend den Bedürfnissen (z.B. Konfiguration der WLAN-Verbindung, des DNS-Servers, des DHCP-Servers etc.) erzeugt wird. Ist für das Netzwerk ebenfalls eine Verbindung zum Internet über Mobilfunk gewünscht, so wird ein 3G/4G USB Modem benötigt (unter der Hardwareliste das E3372h-320 als kompatibles Beispiel, siehe https://consumer.huawei.com/de/support/smart-home/e3372/ für weitere Informationen). Nachdem das Modem mit einer SIM-Karte ausgestattet und angeschlossen wurde, kann die Internetverbindung über die Weboberfläche konfiguriert werden.</p><lb/>
Weitere Informationen über den Router sowie zur Konfiguration sind in den Dokumenten des Herstellers zu finden (https://www.tp-link.com/de/support/download/tl-wr902ac/).</p><lb/>


<p>Im Anschluss wird der Router über ein Patchkabel mit der ersten Switch verbunden, sodass andere Stationen angeschlossen werden können. Der ausgewählte Switch TL-SF1005D (weitere Informationen unter https://www.tp-link.com/de/support/download/tl-sf1005d/) funktioniert Plug and Play, weshalb keine Konfiguration vorgenommen werden muss.</p><lb/>


<p>Damit nun die Grundstruktur des Netzwerkes ausgebaut werden kann (Verbindung zu den Raspberry Pi Stationen und der weiteren Switch) werden zur Überbrückung von längeren Strecken verlegbare Netzwerkkabel (siehe Materialliste) verwendet. Hierbei gilt es die Kabel in den gewünschten Längen herzustellen und mit z.B. Keystone Modulen an den Enden abzuschließen. Diese abgeschlossenen Enden können anschließend mit den jeweiligen Punkten (z.B. Switch, Raspberry Pi) über ein Patchkabel verbunden werden.</p><lb/>


<p>Zur Konfektionierung der Kabel sind die Spezifikationen der jeweiligen Abschlussmodule zu beachten. Die gewählten DN-93615 Keystones ermöglichen eine werkzeuglose Montage und sind somit einfacher zu verwenden. Sollte man mit der Belegung von Keystones keine Erfahrung haben, kann der Montagevorgang an Videos oder Anleitungen nachvollzogen werden (siehe z.B. https://www.youtube.com/watch?v=Fz8UjwIZCS0). Für die Kontaktierung der einzelnen Adern ist es wichtig beidseitig den gleichen Standard anzuwenden, wobei in Europa (historisch bedingt) im Allgemeinen die Belegung nach EIA/TIA-568A verwendet wird. </p><lb/>


<p>Nachdem nun das eigentliche Netzwerk aufgebaut ist und alle Stationen mittels IP kommunizieren können, gilt es die Verbindung zwischen Raspberry Pi und Fahrradampel bzw. normaler Ampel herzustellen. Bezüglich der Fahrradampel sei dabei auf den Hardwarebereich des Projektes verwiesen (https://github.com/Obismadi99/KottiFlow/wiki/Hardware).</p><lb/>
<p> Um eine Verbindung zwischen Raspberry Pi 0 und der Ampel herstellen, existieren einige Möglichkeiten. Die eleganteste wäre dabei von dem Betreiber Zugang zu den Steuersignalen und Schnittstellen der Ampel zu erhalten, sodass die Beziehung des Signals mittels eines ADC Moduls für den Raspberry Pi vorgenommen werden kann und die Auswertung softwareseitig erfolgt. Sollte dies nicht realisierbar sein, kann eine Erkennung der Ampelphasen zum Beispiel über mehrere Lichtsensoren erfolgen, welche den derzeitigen Zustand übermitteln. Hierbei muss zur Vorhersage jedoch mit prädiktiven Algorithmen gearbeitet werden, sodass sich der softwareseitige Aufwand erhöht.
</p>
  </div><lb/>
</body>

Softwareseitig:

Die Realisierung des Netzwerkes mittels Ethernet bietet den Vorteil, dass sämtliche IP basierten Dienste zur Kommunikation und Auswertung bzw. Datensammlung verwendet werden können. Ebenfalls kann über Remote Sessions (z.B. vor Ort mittels WLAN oder über Internet mittels VPN) auf die einzelnen Stationen zugegriffen werde, sodass ein einfacher Zugriff sowie Änderung nachträglich möglich sind. 


Um die Informationen der derzeitigen und künftigen Ampelphasen von dem Raspberry Pi 0 an die anderen Stationen (inklusive Fahrradampeln) zu übertragen lassen sich mehrere Möglichkeiten finden. Ein einfaches Beispiel wäre die Verwendung einer Server Client Verbindung. Hierbei könnte der Raspberry Pi 0 die Informationen auf einem Webserver bereitstellen und aktualisieren, sodass diese für die anderen Stationen per Pull beziehbar sind. Ebenfalls könnte ein System auf Broadcast bzw. Multicast basierendes System realisiert werden, welches den voraussichtlichen Overhead minimiert und weniger Ressourcen bedarf.
Neben diesen Beispielen können entsprechend den persönlichen Bedürfnissen sämtliche IP basierten Protokolle oder Systeme zum Austausch eingesetzt werden.


Stromversorgung:


Um eine Stromversorgung aller Netzwerkkomponenten sowie der LED-Matrizen zu realisieren, bieten sich mehrere Möglichkeiten an. Zum einen können von einem Anschlusspunkt aus, mehrere Stromkabel zu den jeweiligen Komponenten geführt werden, welche somit einzeln angeschlossen werden können. Eine Abwandlung hiervon stellt die Verlegung von Kabeln zu den nächsten Steckdosen oder Stromquellen dar, sodass die gesamte Kabellänge reduziert wird, die Anzahl der Anschlusspunkte sich jedoch erhöht.


Eine andere Möglichkeit würde eine Stromversorgung über POE darstellen. Hierbei können verschiedene Kombinationen aus POE fähigen Geräten (z.B. Switch oder Router) und oder POE Injektoren bzw. Splittern eingesetzt werden, welche die Stromversorgung über das vorhandene Netzwerkkabel vornehmen, wodurch (unter Erhöhung der anfallenden Kosten für Geräte) auf weitere Verkabelung verzichtet werden kann.

# Weiteres Projekt

Im Sommersemester 2022 wurden von der HTW Berlin das Thema der Netzwerkinfrastruktur weiterführend bearbeitet. Das Repo findet sich [hier](https://github.com/martlemoree/netzwerkis).