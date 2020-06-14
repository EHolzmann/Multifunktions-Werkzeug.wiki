Dieses Dokument dient dazu das Bachelorprojekt für das Multifunktionswerkzeug, welches drei verschiedene Tätigkeiten erfüllen kann, zu dokumentieren. 
Dabei sind verschiedene Projektmanagement-Methoden angewandt wurden. Dazu zählen ein Gantt-Chart, die Bestimmung der Stakeholder, eine Anforderunganalyse,  eine Kontextabgrenzung und eine Aufstellung der Arbeitspakete. Zusätzlich sind Randbedingungen definiert, ein Teammanagement-Barometer geführt und ein Glossar angefertigt worden. 

Dieser [Gantt-Chart](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Phasenplan_Bachelorprojekt%C3%BCberarbeitet.xlsx) ist für dieses Projekt erstellt worden.

Dies sind die herausgearbeiteten [Stakeholder](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Stakeholder.xlsx). Es ist nötig diese aufzustellen, um für jeden Beteiligten des Projektes die genauen Anforderungen herauszuarbeiten und alles abzudecken.

Die [Anforderungsliste](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Anforderungen.xlsx) wurde aus den Anforderungen des Auftragstellers erarbeitet. Den Anforderungen sind jeweils Priorität und Verantwortlichkeit zugeordnet. Geringe Prioritäten werden gegebenenfalls erst in zukünftigen Projektphasen realisiert, im der jetzigen Entwicklung steht die wesentliche Funktionalität im Vordergrund.  

Der fachliche Kontext ist in folgender Abbildung dargestellt.
![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Fachlicher%20Kontext.PNG)

Der technische Kontext wird realisiert, in dem den Anforderungen konkrete technische Umsetzungen zugeordnet werden. Diese [technische Kontextabgrenzung](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/TechnischeKontextabgrenzung.xlsx) ermöglicht eine Segmentierung des Projekts in einzelne Arbeitspakete mit konkreten Anforderungen an die jeweilige Umsetzung. 

Für die technischen Umsetzung werden Hardwarekomponenten zugekauft, deren [Datenblätter](https://github.com/EHolzmann/Multifunktions-Werkzeug/tree/master/Datenbl%C3%A4tter) die Spezifikationen der Bauteile erläutern. Als zentrale Steuerung wird ein Raspberry Pi 3B Modell verwendet. 

Es sind 6 [Arbeitspakete](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Arbeitspakete/Arbeitspakete.xlsx) definiert worden. Der Inhalt dieser ist kurz beschrieben und die zugehörigen Komponenten sind aufgeführt. Außerdem ist das zuständige Teammitglied angegeben. Die Workload stellt die Arbeitszeit dar und gibt mit den Beginn- und Enddaten eine Schätzung der beanspruchten Zeit an. 
Des Weiteren sind die [Vor- und Nachbedingungen der Arbeitspakete](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Arbeitspakete/VorNachbedingungenArbeitspakete.xlsx) aufgeführt. Hier ist auch zu erkennen, dass die Arbeitspakete teilweise aufeinander aufbauen und deshalb unter Umständen auf den Abschluss eines Arbeitspaketes gewartet werden muss.

Die [Randbedingungen](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Randbedingungen.xlsx) sind notwendig, um mit einer definierten (Test-)umgebung arbeiten zu können, was die Komplexität der Werkzeug-Plattform verringert.

[Teammanagement-Barometer]

Um die Plattform steuern zu können und somit die Use-Case durchzuführen werden abstrakte Methoden bereitgestellt. Diese stellen die Funktionalitäten der Plattform zur Verfügung. Die Plattform kann vor und zurück bewegt werden, nach links und rechts gedreht und gestoppt werden. Außerdem lassen sich alle Antriebe einzeln um einen gewünschten Winkel rotieren. Der Arm zur Aufsatzhalterung kann auf und ab bewegt werden und eine konfigurierte Ab-Aufbewegung ist in durch die Funktion "piken" implementiert. Eine Detektion von Kollisionsobjekten wird über eine, ab Instanziierung fortlaufende, Ultraschallmessung vorgenommen. Ein minimaler Sicherheitsabstand kann bei der Instanziierung der Klasse "Plattform" vorgegeben werden. Sobald dieser unterschritten wird stoppt die Plattform und lässt sich nur noch rotieren. Zusätzlich kann der zum jeweiligen Zeitpunkt gemessene Abstand abgefragt werden. Die Implementierung ist so aufgebaut, dass die Funktionalität von Motoren (Rotation) und Sensoren (Abstandsmessung) jeweils in einzelnen Klassen zusammengefasst ist. Diese werden dann in weiteren Klassen zu den Funktionalitäten Fortbewegung und Objektdetektion genutzt. Zusammengefügt und genutzt werden diese Funktionalitäten dann in der Klasse Plattform, welche vom Nutzer instanziiert werden kann. Das nachfolgende Klassendiagramm visualisiert den Aufbau der Implementierung. Der [Funktionscode](https://github.com/EHolzmann/Multifunktions-Werkzeug/tree/master/PlattfromCode) wurde in Python geschrieben. 

![](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Klassendiagramm.PNG) 

Folgendes [Glossar](https://github.com/EHolzmann/Multifunktions-Werkzeug/blob/master/Glossar.xlsx) ist während des Projektes geführt worden. Nicht eindeutige und ungewöhnliche Begriffe, die in dieser Dokumentation verwendet werden, sind hier definiert.