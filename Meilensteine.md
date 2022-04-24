# Meilensteine INF - TurtleBot

Konzeption und Implementierung des Softwaregesamtsystems

* Bereitstellung der Kameradaten

* Bereitstellung der Lidardaten

* Kommunikation mit Weboberfläche

* Kommuniktaion Top Down Kamera - Weboberfläche

## Konzeption und Implementierung des Softwaregesamtsystems

### Roboter - Webserver:
* Subscriber für Roboterdaten

### Webserver - Roboter:
* Service: Reihenfolge der Ziele

### VM - Webserver:
* Subscriber Top Down Kamera

### Roboter:
* Subscriber Kameradaten: Modell für Objekterkennung und Segmentierung in einer Node --> Topics: Objektpositionen und Fahrflächen

* Subscriber Lidardaten: Gmapping --> Topics: Karte und Position

* Fahrplanung Node: Informationen zusammenführt --> Topic? Fahrbefehl

### VM:
* Publisher Top Down Kamera


## Schnittstellen mit anderen Teilprojekten:

### UXD - INF: Definition der ausgetauschten Daten zwischen Roboter und Oberfläche

#### Roboters --> UI:
* Karte, Kameradaten
* ggf. Position

#### UI --> Roboter:
* Reihenfolge der Actionfiguren

#### Top Down Kamera --> UI:

* Karte, Position der Objekte, Ziele, Spielfeldbegrenzung und ggf. des Roboters

* ggf. Standort der Münzen

### INF - UXD:
* keine Abhängigkeiten

### INF - KI:
* Bereitstellung der Kameradaten
* Bereitstellung der Lidardaten
* Unterstützung bei den Nodes

### KI - INF:
* Notwendigkeit für weitere Sensordaten


### UXD/KI - INF:
* Testen der Komponenten
* Testen des Gesamtsystems

## Zeitplanung:
* Datenaufnahme im Versuchsaufbau: 26.04.2022

* Beginn Erstellung Node Objekterkennung: 26.04.2022
    * Subscriber für Kameradaten

* Beginn Erstellung Node SLAM: 26.04.2022
    * Subscriber für Lidar-Daten

* Beginn Erstellung Fahrplanungsnode: 13.05.2022
    * Node Objekterkennung & Node SLAM fertig

* Top Down Kamera: Fertig am 08.05.2022

* Fertigstellung der UI: 17.05.2022
    * Schnittstellen endgültig festgelegt

* Testen des Gesamtsystems: 10.06.2022
    * Unit-Tests von den Komponenten; von den Teilgruppen erstellt
    * Funktionierenden TurtleBot

* Präsentation THI: 24.06.2022

## Meilensteine:

* Datenaufnahme im Versuchsaufbau: 26.04.2022
* PoC Kommunikation UI mit Roboter: 17.05.2022
* Anbindung der Top Down Kamera: 08.05.2022
* Objekterkennung/Freiflächensegmentierung: 13.05.2022
* Kartierung/Lokalisierung: 13.05.2022
* Senden von Fahrbefehlen auf Grundlage der Fahrplanung: 27.05.
* Funktionierender Protoyp: 10.06.2022

## Aufgabenverteilung:
* Kameradaten Roboter: Manuel Heins
* Unterstützung Objekterkennungs-Node: Manuel Heins
* Lidardaten Roboter: Alex
* Unterstützung SLAM-Node: Alex
* Kommunikation UI - Roboter: Manuel Voit
* Anbindung Top Down Kamera: Manuel Voit

## Fragen:
* Fährt Roboter Münzen aktiv an oder ist es die Aufgabe des Nutzers den Roboter dazu zu bringen?
* Wie wird die Position des Roboters auf der Karte auf der UI bestimmt? Top Down Kamera oder SLAM?
* Datenaustausch Roboter - UI: Erkennt Figur, sonst keine Daten vom Roboter auf der UI
* Umsetzung des Testkonzepts
* Positionierung der Kamera?

## Nächste Schritte:
* Fertigstellung der Subscriber Kameradaten und Lidar bis 26.04.2022
* Folgende Fragen klären:
    * Position der Kamera
    * Abspeicherung der Tiefeninformationen
* Präsentation über Fortschritt bis Montagnachmittag
* Verbindung zum Roboter herstellen
* Test auf den Roboter