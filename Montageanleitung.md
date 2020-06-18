Die Elektronische Kompenente dieses Projektes wird anhand folgenden Bildes veranschaulicht:

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Schaltplan.png)
Die [Motoren](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/DatenblattSchrittmotorST4118X1404-B.pdf) für den Antrieb und die Hubbewegung der Aufsätze sind baugleich. Alle 3 Motoren werden über jeweils einen [Motortreiber](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/Datenblatt_Motortreiber_drv8833.pdf) gesteuert. 

Weiterhin werden 2 [Ultraschallsensoren](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/TechnischeSpezifikationUltraschallSensor.pdf) verwendet. Die Ultraschallsensoren werden nach diesem [Schema](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/AnschlussUltraschallSensor.pdf) verknüpft. Der [Lichtsensor](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/DatenblattLichtsensorADAFRUIT_1980_ENG_TDS.pdf) ist über einen I2C-Bus mit dem Raspberry Pi 3 Model B verbunden. Eine LED wird für Statusanzeigen genutzt. 

Die Stromversorgung besteht aus 2 Teilen. Es wird ein [Akku für den Raspberry Pi](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/DatenblattVoltcraft-pb-14-powerbank-zusatzakku-li-ion-2600-mah.pdf) mit einer Nennspannung von 5 V benutzt. Dieser ist über ein USB-Kabel auf- und entladbar. Die Stromversorgung für die Motoren besteht aus 3 in Reihe geschalteten [Lithium-Ionen Akkus](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/DatenblattLithiumAkku18650.pdf). Die Akkus besitzen eine gesamte Spannung von 10,8 V. Die einzelnen Zellen können mithilfe eines [Ladegeräts](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Datenblätter/Bedienungsanleitung_TechnischeSpezifikation_Ladegerät.pdf) wieder aufgeladen werden.


Die mechanische Montage der Werkzeugplattform wird in folgenden Schritten durchgeführt (Version 1.2, kann noch abgeändert werden, da nicht alle mechanischen Komponenten zur Verfügung stehen).

Verwendetes Werkzeug: Kreuzschraubendreher, Universalschraubenschlüssel

1.	Verwendete Bauteile: Vorgebohrte Plexiglasplatte, Lenkrolle, 4 x M4 Schraube, 12 x M4 Mutter, 2 x M3 Senkkopfschraube, 2 x M3 Mutter, 3 x Lithium-Ionen Akkumulator, Halterung Lithium-Ionen für Akkumulatoren



M4 Schrauben durch die Löcher der Lenkrolle führen, sodass die Schraubenköpfe auf der Seite der Rolle anliegen. Diese jeweils mit einer Mutter an der Lenkrolle gegen durchrutschen sichern. Anschließend eine weitere Mutter auf jede Schraube drehen und die Schraubenschäfte durch die Löcher in der Plexiglasplatte führen. Nun auf jede Schraube erneut eine Mutter drehen und alle drei Muttern auf jeder Schraube so anziehen, dass die Lenkrolle an der Plexiglasplatte in waage fixiert ist. Nun die Halterung für die Lithium-Ionen Akkumulatoren mit M3 Senkkopfschrauben und Muttern durch die vorgesehenen Löchern in Plexiglasscheibe befestigen, so dass die Muttern auf der Seite der Lenkrolle sitzen und Schraubenkopf und Akkumulatorhalterung auf der anderen Seite platziert sind. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/MontageSchritt1.jpeg)
Anschließend Lithium-Ionen Akkumulatoren in Halterung einsetzen. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/MontageSchritt2.jpeg)

2.	Verwendete Bauteile: Raspberry-Pi, 4 x M4 Schraube, 4 x M4 Muttern, Unter- und Oberseite Raspberry-Pi Halterung,  4 x M2.5 Schraube

Raspberry-Pi in die untere Hälfte der vorgesehenen Halterung einlegen, obere Hälfte darauf platzieren und M4 Schrauben so durch Bohrungen führen, dass die Schraubenköpfe in der oberen Hälfte der Halterung des Raspberry-Pis liegen. Anschließend Schrauben durch Bohrungen in Plexiglasplatte führen und mit Muttern fixieren. 

3.	Verwendete Bauteile: 3D-gedruckte Halterung zur Aufnahme von Antriebsmotoren, Ultraschallsensor und 5V Akkumulator, 10 x M3 Schrauben, 2 x M3 Mutter, 2 x Antriebsmotor, 1 x Ultraschallsensor, 4 x M1 Schraube, 4 x M1 Mutter

Die 3D-gedruckte Akkuhalterung auf der Halterung für die Motoren befestigen, so dass die Schraubenköpfe in der Akkuhalterung liegen und die Muttern sich auf der Unterseite der Halterung für die Motoren befinden. 5V Akkumulator für Raspberry Pi wird in 3D-gedruckter Aufnahme platziert und die zwei Antriebsmotoren werden über jeweils 4 M3 Schrauben an Halterung befestigt. Der Ultraschallsensor wird in die Halterung zwischen den Antriebsmotoren eingesetzt, so dass der Detektionsbereich nach außen gerichtet ist. Über M1 Schrauben und Muttern an Halterung fixieren.

4.	Verwendete Bauteile: Halterung für Breadboard, Breadboard, 2 x M4 Schrauben, 2 x M4 Muttern, 2 x M3 Schraube, 2 x M3 Muttern, Plexiglasplatte mit Montage, 3D-gedruckte Halterung zur Aufnahme von Antriebsmotoren und 5V Akkumulator mit Montage  

M4 Schrauben durch die Halterung für das Breadboard führen, so dass die Schraubköpfe in der Halterung liegen.  Anschließend die M4 Schrauben durch Bohrung in Plexiglasplatte und 3D-gedruckter Halterung führen. Über die Schrauben wird die Halterung am hinteren Ende der Plexiglasplatte befestigt, so dass die Halterung für die Motoren auf derselben Seite angebracht ist wie die Lenkrolle. Daraufhin mit M4 Muttern fixieren. Die Antriebsmotoren befinden sich dann am Ende der Plattform, der Akkumulator ist zwischen Antriebsmotoren und Lenkrolle platziert. Zusätzlich mit M3 Schrauben das mittig liegende Ende der Halterung so an Plexiglasplatte fixieren, dass Muttern auf der Seite der Lenkrolle liegen. Die Anschlusskabel der Motoren werden durch die durch ein Langloch (15 x 10) auf die obere Seite der Plexiglasplatte geführt. 

5.	Verwendete Bauteile: Hubmotor, 3D-gedruckte Hubmotorhalterung, Hubeinheit, 8 x M3 Schrauben

Mit 2 M3 Schauben wird die Hubmotorhalterung an der Plexiglasplatte befestigt, so dass die Muttern auf einer Seite mit der Lenkrolle sind und der Aufbau der Hubmotorhalterung zum seitlichen Rand der Plexiglasplatte zeigt. Der Hubmotor wird dann mit 4 M3 Schrauben an der 3D-gedruckten Hubmotorhalterung befestigt, so dass der Motor bündig mit den Plexiglasplattenkanten abschließt und die Kabel des Motors in Richtung des Breadboards geführt werden können. Im Anschluss wird mit 2 M3 Schrauben der Flansch der Hubeinheit auf der Antriebswelle des Hubmotors fixiert.

6.	1 x Ultraschallsensor, 4 x M2 Schraube, 4 x M2 Mutter, 2 x M2.5 Schraube, 2 x M2.5 Mutter, 2 x Felgenmitnehmer (mit passenden Schrauben), 2 x Rad 

Mit M2 Schrauben die Ultraschallsensoren an der 3D-gedruckten Ultraschallhalterung so befestigen, dass Schraubenköpfe jeweils auf den Ultraschallsensoren anliegen. Den Lichtsensor mit M2.5 Schrauben so an die Unterseite für die Halterung der Motoren montieren, dass sich die Schraubenköpfe auf der Unterseite und die Muttern auf der Ebene der Motoren befinden. Den Lichtsensor so anordnen, dass die Pins durch das vorgesehene Langloch gesteckt werden. Anschließend die Felgenmitnehmer auf Antriebswellen fixieren und Räder aufsetzen.  
