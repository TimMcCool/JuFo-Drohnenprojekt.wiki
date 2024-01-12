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

# Skript 8

Bei Wärmebildern, bei denen der durch die Farbskala abgedeckte Temperaturbereich gegeben ist, kann für jeden Pixel die gemessene Temperatur in °C rekonstruiert werden. Skript 8 liest ein solches Wärmebild und das zugehörige Luftbild ein. Damit die von den Skripten ermittel-ten Indices korrespondieren, wird das Luftbild vor der Auswertung auf das Wärmebild zuge-schnitten und skaliert. 
Das Skript bestimmt zunächst die Indices der grünen und braunen Pixel des Luftbilds mit Skript 1, die Indices der mit Wald bewachsenen Pixel mit Skript 4 und berechnet die exakten Temperaturen des Wärmebilds mit Hilfsprogramm 3. Anschließend bestimmt es folgende Größen :
-	Durchschnittliche Temperatur grüner Pixel [°C],
-	Durchschnittliche Temperatur nicht grüner Pixel [°C],
-	Durchschnittliche Temperatur brauner Pixel [°C],
-	Durchschnittliche Temperatur nicht brauner Pixel [°C],
-	Durchschnittliche Temperatur mit Wald bewachsener Pixel [°C]
-	Durchschnittliche Temperatur nicht mit Wald bewachsener Pixel [°C]
-	Durchschnittliche Temperatur aller Bildpixel [°C],
-	STABW der Temperaturen grüner Pixel [°C],
-	STABW der Temperaturen nicht grüner Pixel [°C],
-	STABW der Temperaturen brauner Pixel [°C],
-	STABW der Temperaturen nicht brauner Pixel [°C],
-	STABW der Temperaturen mit Wald bewachsener Pixel [°C]
-	STABW der Temperaturen nicht mit Wald bewachsener Pixel [°C]
-	STABW der Temperaturen aller Bildpixel [°C],
-	Temperaturbereich (minimale und maximale Temperatur) grüner Pixel,
-	Temperaturbereich brauner Pixel,
-	Temperaturbereich mit Wald bewachsener Pixel,
-	Temperaturbereich aller Bildpixel.

## Programmablaufplan

Der Programmablaufplan ist auf die wesentlichen Programmteile reduziert:

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/ca199b4a-9a65-4773-ac99-4b567d4d016c)

-	Skript 1 liefert zwei 1D Arrays mit den Indices aller grünen und braunen Pixel (in-dices_gruen, indices_braun).
-	Skript 4 liefert ein 1D Array mit Indices aller bewaldeten Pixel (indices_bewaldet).
-	Hilfsprogramm 3 liefert die Temperaturen aller Pixel in einem zweidimensionalen Array namens temperatures (Dimension 1: y-Position des Pixels, Dimension 2: x-Position des Pixels), das mit der np.array.flatten Funktion auf ein eindimensionales Array namens temperatures_flattened reduziert wird.
Die Arrays indices_gruen, indices_braun und indices_bewaldet werden zum Filtern von tem-peratures_flattened verwendet. So werden die Temperaturen grüner / brauner / bewaldeter Pixel ermittelt.


