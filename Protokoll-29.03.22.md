# Protokoll 29.03.22

| Protokollführer | Datum | Ort |
| --- | --- | --- |
| Sophia | 29.03.2022 | Erdgeschoss - J-Gebäude |

## UXD-Update

- Top-down-Kamera benötigt: Nutzer kann in realem Feld Blöcke verschieben und Ziele neu positionieren -> mittels Kamera wird von dem neuen Feld eine digitale Karte erstellt
- Top-down Kamera vorerst wichtiger als Kameradaten von Roboter selbst (Kameradaten von Roboter bisher nur in einem Konzept benötigt)
- Zeigen der aktuellen Position des Roboters in digitaler Ansicht 
- Fragen:
    - Wie ist die Steuerung?
        - Roboter erkennt individuellen Figuren  Reihenfolge der Figuren kann festgelegt werden
        - Startpunkt kann selbst bestimmt werden
        - Geschwindigkeitsänderungen in kleinem Rahmen möglich (Geschwindigkeitsunterschiede vermutlich schwierig für Bahnplanung -> als Extra-Feature für später, falls noch Zeit ist)
    - Wie viele Hindernisse und Ziele werden aufgestellt?
        - Max. 4 Figuren
        - Max. 5 Boxen
- Besprechen der Konzepte/Ideen und deren Umsetzbarkeit


## KI-Wegeplanung-Update

- Top-down Kamera nicht für Kartenerstellung
- Grobes Vorgehen: 
    - Roboter erkundet Umgebung
    - Karte erstellen
    - basierend auf Karte kürzeste Route finden
    - berechneten Weg abfahren
- Benutzen der Bierbänke der THI (für Abgrenzung der Fläche) bei Studienvertretung angefragt (Manu) -> finales OK noch ausstehend
- Evtl. Extra: Münzen im Pfad berücksichtigen (UXD-Idee)  nicht nur kürzesten Weg finden, sondern auch Weg mit meisten Münzen


## KI-Bildsegmentierung-Update
- Aktuell niedrige Framerate der Roboter-Kamera
- Nächste Schritte:
    - Top-down Kamera installieren
    - Probelauf zum Generieren von Daten durchführen
- Wie kommen Daten von Top-down Kamera auf Laptop? Mit langem USB-Kabel 
- Schnittstelle KI-Gruppen: Daten von Bilderkennung und Wegeplanung mappen  Aufgabe im späteren Verlauf einer Gruppe zuweisen


## Informatik-Update
- Personen für Hilfe bei ROS kontaktiert
- Framerate von Kamera aktuell schlecht  Aufgabe: Framerate erhöhen
- Tiefenkamera: 
    - Daten sind verrauscht
    - Verständnis für Ergebnisse fehlt
- Ist die Integration der Odometrie-Daten in die Wegeplanung sinnvoll? Bzw. werden sie benötigt?