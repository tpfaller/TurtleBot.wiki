# Protokoll 03.05.22

| Protokollführer | Datum | Ort |
| --- | --- | --- |
| Sophia | 03.05.1022 | D103 |

## Update KI-Segmentierung
- Schnittstelle mit Bahnplanung:
   - Bahnplanung mit 2D-Karte (nicht mit Punktwolke) -> aus Roboter-Kamera top-down Karte erzeugen
   - für Abstandsschätzung: Daten aus LiDAR oder 3-D Stereokamera (2D-Bild zeigt Winkel zu Objekt, LiDAR zeigt Abstand zu Objekt)
   - Vorteil Kamera: liefert zweites, kalibriertes Bild mit Tiefe (bei LiDAR muss Punktwolke selbst kalibriert werden) -> besser Kamera benutzen
   - während Fahrt: Plan regelmäßig updaten (ca. 2 mal pro Sekunde) -> kein Deep Learning, nur Planung neu berechnen
   - Beginn: einmal drehen zum Orientieren und Aufbauen der Karte
   - 2 Phasen:
      - Orientierungsphase
      - Suchphase

## Update KI-Bahnplanung:
- aktuell: erst Karte erstellen, dann Ziele anfahren
- neue Aufgaben:
   - Hindernis sofort anfahren, wenn bei Erkundung entdeckt
   - mit relativen Koordinaten arbeiten

## Update UXD:
- Schnittstellen zu anderen Gruppen:
   - Informationen von Roboter -> Wann ist das Ziel erreicht?
   - Informationen zu Roboter senden -> Reihenfolge der Ziele
- aktuell warten auf Top-Down Kamera

## Übergabe Projektleitung:
- Neuer Standort Turtlebot: Labor von Dominik

## Update Informatik:
- Teilprojektleitung Informatik: Alexander
- Nächster Schritt: Webserver aufsetzen, der Daten vom Backend ins Frontend bringt