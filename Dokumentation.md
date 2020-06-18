Dieses Dokument dient dazu das Bachelorprojekt für das Multifunktions-Werkzeug, welches drei verschiedene Tätigkeiten erfüllen kann, zu dokumentieren. 

Folgende Aufgabenbeschreibung ist hierbei definiert worden:

_Ziel des Bachelorprojekts ist der Entwurf und die Entwicklung einer mobilen Werkzeug-Plattform. Der Projektablauf soll analytisch und mit Hilfe von (Software-) Engineering Methoden bewältigt werden._
_Die zu erstellende Plattform kooperiert mittels drahtloser Kommunikation. Insbesondere die Kooperation mit autonomen (Segway-)Roboter steht im Fokus. Hier sollen im Vorfeld definierte Tätigkeiten umgesetzt werden. Für die vollständige Erfüllung ist ein mechatronisches System nötig. Die Werkzeug-Plattform benötigt Komponenten aus Maschinenbau und Elektronik, sowie Aktorik und Sensorik. Außerdem ist eine Softwareschnittstelle und ein Debugging-Interface notwendig._
_Die definierten Tätigkeiten sind zum Beispiel das Zeichnen von Mustern oder Bildern und die Beseitigung von Zigarettenstummeln auf einem öffentlichen Platz. Der Bewegungsablauf der Werkzeuge wird von einer Loomo-Plattform gesteuert. Failsafe- und Not-Szenarien sind zu berücksichtigen._
_Die Plattform soll in etwa die Größe einer Hand besitzen und verschiedene Werkzeugaufsätze unterstützen._
_Moderne Entwicklungsmethoden erlauben die Umsetzung in Home-Office Szenarien._

Während des Projektes sind auch verschiedene Projektmanagement-Methoden angewandt wurden. Dazu zählen ein Gantt-Chart, die Bestimmung der Stakeholder, eine Anforderunganalyse,  eine Kontextabgrenzung und eine Aufstellung der Arbeitspakete. Zusätzlich sind Randbedingungen definiert, ein Teammanagement-Barometer geführt und ein Glossar angefertigt worden. 

Dieser [Gantt-Chart](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Phasenplan_Bachelorprojekt%C3%BCberarbeitet.xlsx) ist für dieses Projekt erstellt worden.

Dies sind die herausgearbeiteten [Stakeholder](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Stakeholder.xlsx). Es ist nötig diese aufzustellen, um für jeden Beteiligten des Projektes die genauen Anforderungen herauszuarbeiten und alles abzudecken.

Die [Anforderungsliste](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Anforderungen.xlsx) wurde aus den Anforderungen des Auftragstellers erarbeitet. Den Anforderungen sind jeweils Priorität und Verantwortlichkeit zugeordnet. Geringe Prioritäten werden gegebenenfalls erst in zukünftigen Projektphasen realisiert, im der jetzigen Entwicklung steht die wesentliche Funktionalität im Vordergrund.  

Der fachliche Kontext ist in folgender Abbildung dargestellt.
![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Fachlicher%20Kontext.PNG)

Der technische Kontext wird realisiert, in dem den Anforderungen konkrete technische Umsetzungen zugeordnet werden. Diese [technische Kontextabgrenzung](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/TechnischeKontextabgrenzung.xlsx) ermöglicht eine Segmentierung des Projekts in einzelne Arbeitspakete mit konkreten Anforderungen an die jeweilige Umsetzung. 

Für die technische Umsetzung werden Hardwarekomponenten zugekauft, deren [Datenblätter](https://github.com/EHolzmann/Multifunktions-Werkzeug/tree/master/Datenbl%C3%A4tter) die Spezifikationen der Bauteile erläutern. Als zentrale Steuerung wird ein Raspberry Pi 3B Modell verwendet. 

Es sind 6 [Arbeitspakete](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Arbeitspakete/Arbeitspakete.xlsx) definiert worden. Der Inhalt dieser ist kurz beschrieben und die zugehörigen Komponenten sind aufgeführt. Außerdem ist das zuständige Teammitglied angegeben. Die Workload stellt die Arbeitszeit dar und gibt mit den Beginn- und Enddaten eine Schätzung der beanspruchten Zeit an. 
Des Weiteren sind die [Vor- und Nachbedingungen der Arbeitspakete](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Arbeitspakete/VorNachbedingungenArbeitspakete.xlsx) aufgeführt. Hier ist auch zu erkennen, dass die Arbeitspakete teilweise aufeinander aufbauen und deshalb unter Umständen auf den Abschluss eines Arbeitspaketes gewartet werden muss.

Die [Randbedingungen](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Randbedingungen.xlsx) sind notwendig, um mit einer definierten (Test-)umgebung arbeiten zu können, was die Komplexität der Werkzeug-Plattform verringert.

Mittels eines [Teammanagement-Barometers](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Team-Management-Barometer.xlsx) werden während des Projekts Wahrnehmungen der Teammitglieder bezüglich des Projektzustands dokumentiert. Es lassen sich darauf frühzeitig Maßnahmen ableiten, wenn Motivation, Fortschritt oder Ausrichtung des Projekts abnehmen. 

Hier befinden sich die [CAD-Daten](https://github.com/EHolzmann/Multifunktions-Werkzeug/tree/master/CAD-Modell) nachdenen der Prototyp gefertigt werden soll.
Die folgenden Bilder zeigen den Aufbau des Prototypen in CAD.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-1.PNG)
Dies zeigt die komplette Werkzeug-Plattform.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Platte.PNG)
Auf dieser Platte werden die einzelnen Halterungen und Aufnahmen befestigt.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Akkuhalter.PNG)
Hier erkennt man die eigenkonstruierte Akkuhalterung für die Stromzufuhr des Raspberry Pi.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Aufsatzhalter.PNG) 
Die Halterung für die Aufnahme der einzelnen Werkzeuge, mit denen die Jobs durchgeführt werden.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Batteriehalter.PNG)
Dabei handelt es sich um Halterung für die Stromzufuhr der Motoren.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Breadboard.PNG)
Das Breadboard wird mittels Halterung am Chassis befestigt. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Halterwerkzeug.PNG)
Die Aufnahme des vorderen Ultraschallsensores und dem Hubmotor zur Werkzeugaufnahme erfolgt mithilfe dieser Halterung.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Motorhalter.PNG)
Diese Halterung ist zuständig für die Aufnahme der Antriebsmotoren, des Lichtsensors und des zweiten Ultraschallsensors. Außerdem wird die Akkuhalterung dort befestigt.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-RasperryPi.PNG)
Hier ist die Halterung des Rasperry Pis platziert, über der Batteriehalterung.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Pen.PNG)
Der komplette Aufbau mit Werkzeugaufnahme und dem Stift als Werkzeug.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Pieker.PNG)
Aufbau der Plattform mit Pieker.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-Schaufel.PNG)
Die Schaufel montiert an der Werkzeugaufnahme.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-4.PNG)
Die Werkzeug-Plattform gezeigt von unten. Man erkennt die Befestigung der einzelnen Teile des Chassis an der Platte. Außerdem erkennt man, wie der Lichtsensor an der unteren Seite der Werkzeug-Plattform angebracht ist.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-3.PNG)
Hier die seitliche Darstellung der Werkzeug-Plattform. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/CAD-Bilder/CAD-5.PNG)
Dies ist die Draufsicht auf die Werkzeug-Plattform. Diese stellt gut die Anordnung der einzelnen Teile auf der Werkzeug-Plattform dar.

Das Ausführen der verschiedenen Tätigkeiten wird durch einen Aufsatzarm, der den zuständigen Motor mit dem jeweiligen Aufsatz mechanisch verbindet, ermöglicht. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Aufsatzarm.jpg) 
Die Aufsätze werden in die Schelle gesteckt. Somit verläuft der Aufsatzwechsel schnell und einfach, da kein Werkzeug benötigt wird. Alle Aufsätze besitzen ein Rohr mit dem Durchmesser 10mm, um in die Schelle einklinken zu können. Das "Rohr" bei dem Stiftaufsatz ist der Stift selbst mit einem Durchmesser von 10mm.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Schaufel.jpg)
Die Schaufel dient dazu Papierknäuel vom Bodenaufzuheben. Die Schaufelform ist zu einer Gabel angepasst. So werden Papierknäuel einfacher aufgehoben.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Papierknäuel.jpg)
Die Schaufel kann maximal ein Papierknäuel eines kompletten DIN-A4 Blattes fassen.

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Pieker.jpg)
Mit dem Pieker werden Zigarettenstummel vom Boden aufgehoben und festgehalten. Durch Heißkleber wird eine Nadel an einem Ende des Rohres befestigt. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Stift.jpg)
Der Stift dient dazu Bilder oder Muster auf dem Untergrund zu malen. Der Stift ist als Filzstift mit den Farben Blau, Rot und Schwarz ausgeführt.

Um die Plattform steuern zu können und somit die Use-Case durchzuführen werden abstrakte Methoden bereitgestellt. Diese stellen die Funktionalitäten der Plattform zur Verfügung. Die Plattform kann vor und zurück bewegt werden, nach links und rechts gedreht und gestoppt werden. Außerdem lassen sich alle Antriebe einzeln um einen gewünschten Winkel rotieren. Der Arm zur Aufsatzhalterung kann auf und ab bewegt werden und eine konfigurierte Ab-Aufbewegung ist in durch die Funktion "pieken" implementiert. Eine Detektion von Kollisionsobjekten wird über eine, ab Instanziierung fortlaufende, Ultraschallmessung vorgenommen. Ein minimaler Sicherheitsabstand kann bei der Instanziierung der Klasse "Plattform" vorgegeben werden. Sobald dieser unterschritten wird stoppt die Plattform und lässt sich nur noch rotieren. Zusätzlich kann der zum jeweiligen Zeitpunkt gemessene Abstand abgefragt werden. Die Implementierung ist so aufgebaut, dass die Funktionalität von Motoren (Rotation) und Sensoren (Abstandsmessung) jeweils in einzelnen Klassen zusammengefasst ist. Diese werden dann in weiteren Klassen zu den Funktionalitäten Fortbewegung und Objektdetektion genutzt. Zusammengefügt und genutzt werden diese Funktionalitäten dann in der Klasse Plattform, welche vom Nutzer instanziiert werden kann. Das nachfolgende Klassendiagramm visualisiert den Aufbau der Implementierung. Der [Funktionscode](https://github.com/EHolzmann/Multifunktions-Werkzeug/tree/master/PlattfromCode) wurde in Python geschrieben. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Klassendiagramm.PNG) 

Folgendes [Glossar](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Glossar.xlsx) ist während des Projektes geführt worden. Nicht eindeutige und ungewöhnliche Begriffe, die in dieser Dokumentation verwendet werden, sind hier definiert.