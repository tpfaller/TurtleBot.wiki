# Protokoll 22.03.22

| Protokollführer | Datum | Ort |
| --- | --- | --- |
| Sophia | 22.03.2022 | D103 |


## Umsetzungsmöglichkeiten
- Option 1: Ende to End:
   - Reaktion basierend auf aktuellem Kamerabild (z.B. fahren, bremsen, lenken)
   - viele Daten notwendig
- Option 2: Sensorik nutzen:
   - Erfassen des Umfelds und Erstellen einer Karte
   - Routenplanung basierend auf Karte
   - Ständiger Abgleich von Realität und Karte: Wo bin ich? Wo sollte ich sein? 
      - Realität unterscheidet sich von Theorie
      - Weg des Roboters in der Realität anders als geplant
         -> Stichwort: SLAM
- Gewählte Option: Option 2

## Rahmenbedingungen
- Ist die Größe der Grundfläche konstant oder variabel?
   - konstant
- Wie viele Boxen werden verwendet?
   - variabel
- Welche und wie viele Ziele werden angefahren?
   - Comicfiguren
   - Anzahl variabel (max. 4)
- Wie wird die Begrenzung der Fläche gekennzeichnet?
   - Bierbänke
- Ist die Startposition immer gleich oder variabel?
   - variabel
- Wie sieht das Bild aus, dass die Kamera liefert?
   - Kisten versperren Sicht und verdecken Ziele
   - Ergebnisse von Fahrt des Bots -> folgen noch
- Wie bekomme ich Trainingsdaten?
   - Echtdaten

## Brainstorming
- 2D-Karte vom Umfeld erstellen (laut Dokumentation mit ROS möglich)
- Verwenden des Lidar-Sensors zur Abstandsüberprüfung
- Einheitliche farbige Kennzeichnung der Kartons eventuell hilfreich
- QR-Code/eindeutiges Zeichen in Box -> Identifikation der Boxen mittels Kamera aus Vogelperspektive (Dimension jeder Box hinterlegt)
- Problem: Kamera kann 20/30 cm vor Roboter nicht auf den Boden sehen -> unbedingt beachten!
- 1. Schritt: feste Begrenzung, feste Hindernisse, Figuren variieren
- für Benutzer: Live-Stream der Kamera -> Feld aus Sicht des Roboters

## Nächsten Schritte
- Fläche mit Boxen und Comicfiguren aufbauen, Roboter fahren lassen, Daten generieren 
- Roboter einmal um jede Comicfigur fahren lassen  Bild aus jeder Perspektive

## Gruppeneinteilung
- Gruppe 1: Segmentierung + Objektdetektion:
   - Christian T., Dominik, Lukas, Thomas
- Gruppen 2: Kartenerstellung + Bahnplanung:
   - Christian B., Corinna, Emanuel, Sophia

## Absprache mit UXD
- Verschiedene Schwierigkeitslevel: Anzahl, Position der Boxen je nach Level variieren
- Fläche auf Webseite mit Positionen der Boxen -> KI-Gruppe erstellt 2D-Karte, kann UXD-Gruppe benutzen
- Kann Bot über Boxen sehen?
   - Nein
   - Kamera-Bilder des Bots UXD-Gruppe zeigen (sobald vorhanden)
   - Position des Bots auf Webseite anzeigen
   - Live-Stream der Kamera übertragen
   - Live-Segmentierung auf Webseite zeigen -> KI liefert Segmentierung
   - Orientierung des Roboters: Wo ist Bot? Kennzeichnung mit Himmelsrichtungen oder andere Möglichkeit?
      - KI- oder UXD-Aufgabe?

## Offene Fragen
- Was kann mit 2D/3D Karte gemacht werden?
- Tag der offenen Tür: findet Vorstellung in Aula oder in einem Raum statt? -> Absprache
- Können wir die Bierbänke von der THI verwenden?