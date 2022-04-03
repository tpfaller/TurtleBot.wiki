## Rahmenbedingungen 
- Gleich große Fläche für Roboter -> Nicht zu groß für Path-Finding Algorithmus 
- Objekte/ Hindernisse, dich sich verändern können -> Anzahl wichtig? 
- Roboter soll den kürzesten Weg ansteuern
- Muss die Gegend zunächst „erkunden“ von zufälligem Startpunkt
- Roboter soll nirgends anstoßen -> eigene Größe + Spielraum

## Zufälliges platzieren + Erkunden -> Map generieren
- Zufällig im definierten Feld platzieren 
- Drehen um 360° und Lider-/ Tiefenkamerainfos scannen
	-> Map währenddessen erstellen z.B. mit Pose Graph Optimization
	-> Schnittstelle ROS Infrastruktur MAP + UXD für Visualisierung?
- Fahre weiter in Richtung Wand (oder eine Richtung) und update Map
	-> Begrenzung der Max. Distanz, die zu fahren ist?
- An Wand angekommen, fahre einmal außen rum + update Map „on the go“
	-> „genug“ gescannt -> bleibe stehen und gib „Piepton“ aus

## Ergebnis: 	
- 2D Map der Umgebung
- Wissen über Startposition der Objekte (über Objekterkennung)

## Pathfinding -> Finde kürzesten Weg zu Objekten
- Verwende 2D Map und überführe sie in eine Binary Occcupancy Grid
	-> Frei = 0 	Objekt = 1 	Hindernis = 2
- Suche mittels A*/ RTT*/ Dijkstra des kürzesten Weg von der vorgegebenen Reihenfolge der Objekte, ohne Hindernisse anzufahren
	-> Suche über Occupancy Grid 
- Fahre ohne Hindernisse zu berühren und gib „Piepton“, wenn Objekt erreicht wurde
- Beende mit 3 Pieptönen und einen Dreher

   -> Plan B: Online/ virtuell in einer Simulation den Roboter trainieren
