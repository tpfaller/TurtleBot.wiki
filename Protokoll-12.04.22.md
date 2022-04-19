# Protokoll 12.04.22

| Protokollführer | Datum | Ort |
| --- | --- | --- |
| Quirin | 12.04.2022 | D103 |

## Allgemein

- Schön sagt, wir sollen QR Codes für Top Down Kamera nehmen (sieht nicht schön aus, aber zuverlässige Erkennung) → evtl. Stück Papier auf Kopf kleben? Oder bevor das Spiel losgeht, die Figuren zuweisen
- Schön fragt, warum wir uns für dieses Labeling Tool entschieden haben → evtl. läuft das nicht so flüssig, dann Tool nach 100 Bildern nochmal überdenken
- evtl. will nicht jeder seinen Namen eingeben
    - Name am Anfang abfragen oder doch erst am Ende, dass ich auch die Möglichkeit habe - je nach Ergebnis - vielleicht doch nicht meinen echten Namen einzugeben
    - Möglichkeit, zufälligen Namen zu generieren
- Schön gefällts, wie wir vorankommen

## Was muss mindestens funktionieren (kritisch) und wie wird es gewährleistet?

- Informatik
    - Kommunikation (durch Unit Test, Integration Test)
- UXD
    - Erkennung des Spielfelds (durch Aufbau + Test)
    - Spielkonzept (durch Nutzerstudie mit unvoreingenommenen Personen)
    - wichtig: Fail Cases identifizieren, damit Nutzer nicht auf bekannte Bugs/fehlende Funktionen treffen
- KI - Bahnplanung
    - SLAM (durch Test in Simulation & echter Welt)
- KI - Objekterkennung
    - Object Detection (durch IoU) → Mapping (durch Test)
    

Wie garantieren wir, dass es im Juni funktioniert?

- Meilensteine, auch wenn wir agil arbeiten
- regelmäßige Überprüfung, ob Meilensteine erreicht wurden oder werden können

## TODOs

- Schön ist die nächsten 2 Wochen nicht da, wir sollen ihm an den Tagen einfach die Präsentation schicken
- in 2 Wochen Meilensteine vorlegen und Abhängigkeiten untereinander definieren!