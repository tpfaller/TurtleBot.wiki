Protokoll 03.05.22
Update KI-Segmentierung
•	Schnittstelle mit Bahnplanung:
o	Was  brauchen zur Bahnplanung ist 2D karte und nicht Punktwolke
o	In Karte Planen, wie wir fahren
o	Daten aus LiDAR oder 3-D Stereokamera gebraucht, um Abstand zu schätzen
o	In 2-D Bild sehe ich, in welchem Winkel Objekt zu Roboter liegt, mit LiDAR sehe ich Abstand des Hinderniss zu Roboter
o	Abstand entweder über Stereokamera oder mit LiDAR
o	Vorteil Kamera: liefert zweites, kallibriertes Bild mit Tiefe (mit Lidar muss Punktwolke selbst kalibriert werden)
o	Empfehlung Schön: mit Stereokamera arbeiten, wenn beiden Karten schon kallibriert sind
o	Wir müssen aus Roboter Kamera top-down ansicht Karte erzeugen
o	Während Roboter fährt, immer wieder Kameradaten von Roboter senden, um Plan nach zu justieren (ca. 2 mal pro Sekunde) 
o	Am Anfang einmal drehen zum Orientieren und Karte aufbauen
o	2 Phasen:
	Orientierungsphase
	Suchphase
o	Je öfter Karte upgedatet wird, desto genauer, aber auch desto mehr Rechenleistung
o	Bei Controlling (Karte updaten) kein Deep Learning, nur Planung neu berechnen -> jede Sekunde Algorithmus für Bahnplanung neu berechnen lassen
o	Wie macht Roboter kenntlich, dass Ziel erreicht?
o	Wichtig: wie weit sind die klassifizierten Objekte von mir weg? -> zum Erstellen der 2D Karte
o	Kommt Tiefenbild von Stereokamera, das eins zu eins Karte mappt -> nichts mehr weiter machen 😊

Update KI-Bahnplanung:
•	Nicht erst komplette Karte erstellen -> wenn Ziel bei erkundung gesehen wird, Karte erstellen unterbrechen und hin fahren
Update UXD:
•	Schnittstellen zu anderen Gruppen:
o	Infos von Bot (Ziel erreicht)
o	Infos zu Bot (Fahre dieses Ziel als erstes an)
•	Warten aktuell auf:
o	Top down Kamera
Übergabe Projektleitung:
•	Teilprojektleitung Informatik: Alexander
•	Neuer Standort Turtlebot: Labor von Dominik (bzw. Thomas Grauschopf (?)) -> braucht immer jemanden zum Tür aufmachen
Update Informatik:
•	Nächster Schritt: Webserver aufsetzen, der Daten vom Backend ins Frontend bringt
Organisatorische Dinge Schön:
•	
