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

# Skript 5

Bei Wärmebildern, bei denen der durch die Farbskala abgedeckte Temperaturbereich nicht festgelegt ist, werden die Temperaturen von der Kamera so in Farben um¬gerechnet, dass das die Farbskala den Temperaturbereich zwischen der niedrigsten und der höchsten gemes¬senen Temperatur abdeckt. D. h., die höchste Temperatur wird immer hellrot und die niedrigste Temperatur dunkelblau dargestellt und die dazwischenliegenden Temperaturen werden der Farbskala entsprechend abgestuft dargestellt.
Bei solchen Bildern kann auch ein Filtern nach HSV-Farbbereichen im Wärmebild vorge-nommen werden, um „kalte“ bzw. bewaldete Pixel zu filtern. Beim Kalibrieren von Skript 4 wurde für bias der Wert 0,42 bestimmt. Es muss also ein Farbbereich festgelegt werden, der die unteren 42 ca. % der Farbskala abdeckt:

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/7b023c3d-4f97-4b9b-8b51-70cd6d01a8d2)

_Wärmebild-Farbskala, auf der die unteren ca. 42 % der Farbskala mit einer eckigen Klammer markiert sind_

Ein HSV-Farbbereich, der dies gewährleistet: 96 <= H <= 240, 0 <= S <= 100, 0 <= V <= 100 Dieser wird in Skript 5 zum Herausfiltern von bewaldeten Pixeln verwendet. Alle Pixel, bei denen die HSV-Werte im oben genannten Farbbereich liegen, werden als bewaldet klassi-fiziert.

## Anwendbarkeit

Diese Auswertungsmethode macht – aus demselben Grund wie bei Skript 4 - nur bei Wärme-bildern Sinn, die genau zwei Flächentypen beinhalten, von denen einer Wald ist.

# Analyse von Bildern mit k-Means-Clustering

Bei k-Means Clustering handelt es sich um ein Verfahren zur Bildung von Gruppen beste-hend aus „ähnlichen“ Datenpunkte (bzw. Datenpunkte, die zueinander einen geringen eukli-dischem Abstand haben), das in einer vorher festgelegten Anzahl an i Iterationen durchge-führt wird. (Bei den Datenpunkten handelt es sich entweder um Arrays bestehend aus n Ele-menten oder um Tupel, Tripel, etc.) Dabei wird eine ebenfalls vorher festgelegte Anzahl von k Gruppen (Clustern) gebildet. Der Mittelpunkt eines Clusters wird als Centroid bezeichnet. Die Centroide werden bei der Initialisierung auf die Positionen zufälliger Datenpunkte ge-setzt. In jeder Iteration im Clustering-Prozess werden zunächst alle Datenpunkte dem Cluster zugeordnet, dessen Centroiden sie am nächsten sind (Die „Nähe“ zweier Datenpunkte wird durch den e euklidischen Abstand bestimmt), anschließend werden die Positionen der Centroide aktualisiert: Jeder Centroid wird dabei auf den Mittelpunkt aller Datenpunkte ge-setzt, die dem Cluster des jeweiligen Centroiden zugeordnet sind.
Bei der Auswertung von Bildern mit k-Means werden die einzelnen Bildpixel anhand ihrer RGB-Farbtripel als Datenpunkte (R,G,B) betrachtet, zwischen denen euklidische Abstände bestimmt werden können. Die Pixel des Eingabebildes werden anhand ihrer RGB-Farben in k Cluster eingeteilt, die Anzahl an Clustern wird vom Entwickler bei der Implementierung fest-gelegt. Eine allgemeine Implementierung von k-Means erfolgt in der Datei kmeans.py. Die Auswertung ist zeitaufwändig und daher nur praktikabel, wenn die Eingabebilder auf eine Breite von maximal 200 Pixeln skaliert werden.
Die Auswertung von Luftbildern mit k-Means liefert keine überzeugenden Ergebnisse, wie dieses Beispiel (Tab. 11) zeigt:

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/233f567f-5a2a-40ea-9b55-eca32062b502)

Es kommen zwei Bilder heraus. Auf jedem Bild (Ausgabe links und rechts) ist einer der bei-den Cluster weiß eingefärbt (bzw. die Pixel, die dem jeweiligen Cluster zugeordnet sind, sind weiß eingefärbt). Wie man sieht, stimmt keiner der Cluster genau mit einem Vegetationsbe-reich überein. Für die Auswertung von Wärmebildern ist k-Means Clustering deutlich besser geeignet, da die meisten Wärmebilder zwei Temperaturcluster (Wald und kein Wald) aufwei-sen, die mit k-Means Clustering sehr genau voneinander separiert werden können.

# Skript 6

**Zweck:** Bestimmung des Waldanteils eines Wärmebildern mit k-Means Clustering

**Eingabe:** Ein Wärmebild und das dazugehörige Luftbild

## Programmablaufplan

Verwendetes Farbmodell: RGB. Clustern des Eingabe-Wärmebilds mit k-Means (wie im Vorkapitel beschrieben) in 5 Iterationen (2 Cluster). Die Clusterzahl ist fest einprogrammiert, da die meisten Wärmebilder zwei Temperaturcluster (Wald und kein Wald) aufweisen. Folg-lich können nur solche Wärmebilder mit Skript 6 ausgewertet werden (es sei denn, die Clus-teranzahl wird manuell abgeändert; dies ist allerdings mit größerem Aufwand verbunden, wenn größere Datensätze mit Skript 6 ausgewertet werden). Auch die Anzahl an Iterationen ist fest einprogrammiert, da sich 5 Iterationen beim Testen an den Kalibrierungsbildern stets als ausreichend erwiesen haben .
Skript 6 importiert die in der Datei kmeans.py vorgenommene Implementierung von k-Means Clu¬stering. Das Skript bestimmt nach dem Clustern automatisch den kälteren der beiden Cluster. Hierfür wird das Cluster bestimmt, bei dem die im Cluster liegenden RGB-Farbtripel den höheren durchschnittlich B-Wert haben. Alle zum kälteren Cluster gehörenden Pixel werden im Eingabe-Wärmebild weiß eingefärbt, zur Visualisierung werden sie auch im zuge-hörigen Luftbild weiß eingefärbt.

## Ausgabe

-	Anteil der Pixel, die sich im kälteren Cluster befinden (Waldanteil), bezogen auf das Gesamtbild
-	Eingabe-Wärmebild, auf dem alle sich im kältesten Cluster befindenden Pixel weiß eingefärbt sind
-	Das zum Eingabe-Wärmebild gehörende Luftbild (auf das Wärmebild zugeschnitten), auf dem zu Visualisierungszwecken alle im Wärmebild weiß eingefärbten Pixel auch weiß eingefärbt sind