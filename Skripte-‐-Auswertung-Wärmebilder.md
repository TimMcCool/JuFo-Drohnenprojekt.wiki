# Skript 4

## Zweck und Programmablaufplan

Skript 4 ermittelt den mit Wald bewachsenen Bereich durch das Filtern „kalter“ Pixel.   Dies funktioniert, da auf den Wärmebildern Wald kälter als Wiese und nicht mit Pflanzen bewach-sener Bereich ist (siehe Kap. 2.3.2, Tab. 2).
Das Programm geht wie folgt vor:
1.	Für jeden Pixel des Wärmebilds wird mit Hilfsprogramm 2 die Temperatur t bestimmt, die der Pixel darstellt  ,
2.	Temperaturen normalisieren: Die in Schritt 1 berechneten Werte für die Temperaturen werden nun so normalisiert, dass sie alle im Bereich [0;1] liegen. Hierfür wird folgende Formel verwendet: t_normalisiert = (t – t_min) / (t_max – t_min)
t_max bzw. t_min entsprechen dabei der höchsten bzw. niedrigsten Temperatur, die im Bild auftritt
3.	Filtern der „kalten“ bzw. mit Wald bewachsenen Pixel: Es werden alle Pixel gefiltert, bei denen die normalisierte Temperatur kleiner als ein Parameter namens bias ist. Für bias wird der Wert 0,42 festgelegt  .
Um zu verifizieren, dass der Parameter bias richtig kalibriert ist bzw. das Programm wirklich Waldgebiete herausfiltert, ist es sinnvoll, den als Wald identifizierten Bereich auch im zum Eingabe-Wärmebild gehörenden Luftbild zu visualisieren.

**Laufzeitanalyse:** Das Skript selbst enthält keine Schleifen, es importiert und führt allerdings Hilfsprogramm 3 aus, das in zwei verschachtelten for-Schleifen insgesamt über jeden Bildpixel einmal iteriert. Die Laufzeit beträgt somit O(n); n = Anzahl Bildpixel

## Eingabe

Das Programm nimmt ein Wärmebild, das dazugehörige Luftbild und den Wert für bias.

## Ausgabe

-	Waldanteil bzw. Anteil der „kalten“ Pixel,
-	Eingabe-Wärmebild, auf dem alle „kalten“ Pixel weiß eingefärbt sind,
-	Das zum Eingabe-Wärmebild gehörende Luftbild (auf das Wärmebild zugeschnitten), auf dem zu Visualisierungszwecken alle „kalten“ Pixel weiß eingefärbt sind.

## Beispielausgabe

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/0b46a8d0-8206-4fa9-ac71-0e24fd093f5d)

Erfolg liegt im obigen Beispiel vor, denn wie man sehen kann sind genau die kalten Bereiche (t < bias) in beiden ausgebebenen Bildern weiß eingefärbt. 

## Anwendbarkeit

Diese Auswertungsmethode macht nur bei Wärmebildern Sinn, die genau zwei Flächentypen beinhalten, von denen einer Wald ist. Bei Bildern, die keinen Wald enthalten (wie z.B. im Bild unten), entspricht der Anteil des kälteren Bereichs nicht dem Waldanteil, da kein Wald vor-handen ist. Solche Bilder sollten nicht mit Skript 4 ausgewertet werden:

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/11caa0ad-83b3-4c65-af79-b0d54b439f12)
