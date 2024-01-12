# Skript 7

**Zweck:** Bestimmung der Schnittmengen von grünen Pixeln und Wald / Nicht-Wald.

**Eingabe:** Ein Wärmebild und das dazugehörige Luftbild

## Programmablauf

Die Bilder werden eingelesen und das Luftbild wird auf die Maße des Wärmebilds zugeschnitten und skaliert, sodass beide Bilder denselben Bereich abdecken. Anschließend werden mit Skript 1 die grünen Bereiche im Luftbild und mit Skript 5 die be-waldeten Bereiche im Wärmebild bestimmt (Skript 1 und 5 werden in Skript 7 importiert). Das Programm bestimmt folgende Schnittmengen zwischen den Auswertungsergebnissen von Skript 1 und Skript 5:
-	Grüner Wald: Schnittmenge grüner und bewaldeter Pixel,
-	Grüne Wiese: Schnittmenge grüner und nicht bewaldeter Pixel .

## Ausgabe

Die bestimmten Schnittmengen werden im Eingabeluftbild visualisiert (weiß einge-färbt) und die Anteile der Schnittmengen am Gesamtbild werden ausgegeben.

## Beispielausgabe

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/19ec0421-3179-4b98-bec2-7c6ca20443b3)
