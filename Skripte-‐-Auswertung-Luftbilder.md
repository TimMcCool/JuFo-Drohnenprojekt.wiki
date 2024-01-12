# Skript 1

**Verwendetes Farbmodell:** HSV

**Zweck:** Erkennen von grünen und braunen Vegetationsbereichen in Luftbildern zum Be-stimmen des Grünanteils bzw. Braunanteils. Hierfür werden dem Skript als Eingabe mehrere HSV-Farbbereiche gegeben, die alle grünen bzw. braunen Farbtöne enthalten.

Ein HSV-Farbbereiche definiert sich dabei durch die konstanten Parameter min_h, max_h, min_s, max_s, min_v, max_v. Damit ein Pixel im Farbbereich liegt, muss folgendes für das (H, S, V)-Farbtripel des Pixels gelten: min_h <= H <= max_h; min_s <= S <= max_s; min_v <= V <= max_v.

Es werden alle Pixel als grün bzw. braun klassifiziert, bei denen die Pixelfarbe sich in min-destens einem der vorgegebenen grünen bzw. braunen Farbbereiche befindet.

## Eingabe

Das Skript nimmt als Eingabe das zu verarbeitende Bild sowie die vorgegebenen HSV-Farbbereiche, die im Programmcode folgendermaßen spezifiziert werden:

h_bereiche = [(min_h1, max_h1), (min_h2, max_h2), … ]
s_bereiche  = [(min_s1, max_s1), (min_s2, max_s2), … ]
v_bereiche = [(min_v1, max_v1), (min_v2, max_v2), … ]
Der erste Farbbereich erstreckt sich vom HSV-Farbtripel (min_h1, min_s1, min_v1) zum Farbtripel (max_h1, max_s1, max_v1), der zweite Farbbereich erstreckt sich von (min_h2, min_s2, min_v2) zu (max_h2, max_s2, max_v2) usw. Es können beliebig viele Farbbereiche angegeben werden.
Ausgabe:
-	Anteil der Pixel, die sich in mindestens einem der vorgegebenen Farbbereiche befinden (= Grünanteil / Braunanteil), am Gesamtbild
-	Das verarbeitete Eingabebild, auf dem alle grünen bzw. braunen Pixel weiß eingefärbt sind

## Kalibrierung der vorgegebenen Farbbereiche
Die Farbbereiche werden manuell so angepasst, dass für die Kalibrierungsbilder möglichst optimale Ergebnisse  erzielt werden. Für grüne Vegetation ergeben sich dabei folgende Farb-bereiche (siehe Kap. 9.4):
-	Farbbereich 1:
60 <= H <= 180; 11 <= S <= 100; 0 <= V <= 100
-	Farbbereich 2:
180 <= H <= 300; 2 <= S <= 30; 0 <= V <= 20
Für braune Vegetation ergeben sich folgende Farbbereiche :
-	Farbbereich 1:
0 <= H <= 60; 8 <= S <= 100; 0 <= V <= 100
-	Farbbereich 2:
300 <= H <= 360; 8 <= S <= 100; 0 <= V <= 100

## Programmablaufplan

![image](https://github.com/TimMcCool/scratchattach/assets/53166177/e568171a-4e8b-4f21-977e-11c2045ce754)

Das Bild wird vom Programm zunächst als dreidimensionales numpy Array namens pix ein-gelesen (Dimension 1 gibt die y-Koordinate des Pixels an, Dimension 2 gibt die x-Koordinate des Pixels an, Dimension 3 unterscheidet zwischen dem R, G und B Wert des Pixels).
Dieses Array wird anschließend in die eindimensionalen Arrays r, g und b umgewandelt . Im Array r sind die R-Werte, im Array s die S-Werte und im Array b die B-Werte aller Pixel an-einandergereiht. Somit benötigt man nur einen Index, um auf den R-, G- oder B-Wert eines Pixels zuzugreifen, was ein Filtern der Pixel erleichtert.
r, g und b werden mit der rgb_to_hsv-Funktion  in die Arrays h, s und v konvertiert. Danach folgen Schritte zum Herausfiltern aller Pixel, bei denen die HSV-Werte in einem der gegebe-nen Farbbereiche liegen. Die mark_area Funktion  wird anschließend zum weißen Einfärben der in den Farbbereichen liegenden Bildpixel verwendet.

## Beispielausgaben

![image](https://github.com/TimMcCool/scratchattach/assets/53166177/a551740f-71df-421a-9749-241501aa0224)

Im obigen Beispiel werden die Pixel, auf denen grüne Vegetation abgebildet ist, korrekt her-ausgefiltert; die entsprechenden Flächen sind in der ausgegebenen Grafik weiß eingefärbt.

![image](https://github.com/TimMcCool/scratchattach/assets/53166177/0d2e3e77-2b38-44e0-b998-19bb938acbdc)

Im obigen Beispiel werden die Pixel, auf denen braune Vegetation abgebildet ist, ebenfalls korrekt herausgefiltert; die entsprechenden Flächen sind in der ausgegebenen Grafik weiß eingefärbt.

# Skript 2

**Verwendetes Farbmodell:** RGB

**Zweck:** Erkennen von grünen Vegetationsbereichen in Luftbildern zum Bestimmen des Grünanteils.
Auch das RGB-Farbmodell kann hierfür verwendet werden. Im grünen HSV-Bereich (60 <= H <= 180) treffen folgende Aussagen auf die RGB-Farbtripel zu: G > R und G > B. Anders formuliert: G/R > 1 und G/B > 1. Es existiert folgender Zusammenhang zwischen den RGB-Werten und der Sättigung (S) und Helligkeit (V) eines Grüntons (siehe Abbildung):

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/5c1822d5-2b99-4d92-8c92-a4bb3c790cea)

Zum Filtern grüner Vegetation wird ein Farbbereich aufgestellt, der sich durch das G/R- und G/B-Verhältnis bzw. über den Parameter min_gr_gb_quot definiert: Damit ein Pixel im durch min_gr_gb_quot definierten Farbbereich liegt, müssen für ihn die Bedingungen G/R > min_gr_gb_quot und G/B > min_gr_gb_quot gelten.
Der durch min_gr_gb_quot = 1 definierte Farbbereich enthält folglich alle Grüntöne (also sowohl helle als auch dunkle und sowohl gesättigte als auch ungesättigte Grüntöne). Um den Farbbereich auf helle, gesättigte Grüntöne zu reduzieren, wird min_gr_gb_quot auf 1,05 er-höht. Dies sorgt dafür, dass gesättigte Grüntöne wie (201, 204, 200) jetzt nicht mehr Teil des Farbbereichs sind. Es sorgt allerdings auch dafür, dass dunkle Grüntöne wie (41, 43, 35) nicht mehr im Farbbereich liegen, obwohl sie eigentlich das Grün von Vegetation abbilden.
Dieses Problem kann behoben werden, indem eine Konstante c mit einem Wert im Bereich [0;9] eingeführt wird, um die alle G-Werte erhöht werden, bevor G/R und G/B berechnet wird. Hierdurch werden vor allem dunkle Grüntöne Teil des Farbbereichs, da diese niedrigere R, G und B Werte haben als helle Grüntöne (s. obige Abbildung); das Erhöhen des G-Werts hat für dunkle Grüntöne also eine größere Auswirkung auf das G/R und das G/B Verhältnis.

## Eingabe

Das zu verarbeitende Bild und der Parameter min_gr_gb_quot, für c ist der Wert 3 fest ein-programmiert (Tests an Kalibrierungsbildern haben ergebn, dass 3 ein günstiger Wert für c ist).

## Ausgabe

-	Anteil der Pixel, die im durch min_gr_gb_quot definierten Farbbereich liegen (= Grünan-teil)
-	Das verarbeitete Bild, auf dem alle im Farbbereich liegenden Pixel weiß eingefärbt sind

## Programmablaufplan

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/26346c26-ad05-4d15-8bc1-ef9d6d237a20)

**Laufzeitanalyse:** Das Skript hat eine konstante Laufzeit O(1), da keine for-Schleifen vorkommen. Es wird hier-bei davon ausgegangen, dass in Python eingebaute Funktionen sowie numpy-Funktion eine konstante Laufzeit haben.

## Beispielausgabe

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/cda90564-68ba-4d5e-8543-8e3f6fa8bf8b)

Im obigen Beispiel werden die Pixel, auf denen grüne Vegetation abgebildet ist, korrekt her-ausgefiltert; die entsprechenden Flächen sind in der ausgegebenen Grafik weiß eingefärbt.

# Skript 3

**Verwendetes Farbmodell:** RGB

**Zweck:** Finden von grünen und braunen Vegetationsbereichen in Luftbildern, Bestimmen des Grünanteils / Braunanteils. Hierfür werden Pixel herausgefiltert, deren Farbtripel „nahe“ an gege¬be¬nen Referenz-Farbtripeln grüner bzw. brauner Vegetation liegen. Die „Nähe“  / „Ähn-lichkeit“ zweier Farbtripel wird hierbei durch die Berechnung des euklidischen Abstands zwi-schen den Farbtripeln bestimmt.

## Eingabe

Das Programm nimmt das zu verarbeitende Bild und als Parameter die Zahl max_distanz und die Liste farbtoene mit den gegebenen RGB-Referenz-Farbtripeln, die aus einer JSON-Datei eingelesen werden. Die Zahl max_distanz gibt dabei den maximalen euklidischen Abstand an, den zwei Farbtripel haben dürfen, um als „ähnlich“ zu gelten (mehr dazu unter Programmab-laufplan).
Als Referenzfarbtöne können dem Programm sowohl Grüntöne von gesunder Vegetation als auch Brauntöne von verdorrter Vegetation gegeben werden.

## Programmablaufplan

Die Berechnung der euklidischen Abstände ist zeitaufwändig. Um die Evaluierungszeit des Programms zu begrenzen, wird das Eingabebild zunächst auf eine Breite von 200 Pixeln skaliert.

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/ee54fea0-8039-42ea-8bc3-9f94c3231571)

Die Pixel des Bilds werden von Programm als dreidimensionales Array namens pix eingele-sen (Dimension 1 gibt die y-Koordinate des Pixels an, Dimension 2 gibt die x-Koordinate des Pixels an, Dimension 3 unterscheidet zwischen dem R, G und B Wert des Pixels).
Dieses wird anschließend in ein zweidimensionales Array namens pix_flattened konvertiert, in dem die RGB-Farbtripel aller Pixel aneinandergereiht sind (Dimension 1 gibt den Index des Pixels im Array an, Dimension 2 unterscheidet zwischen dem R, G und B Wert).
Zum Filtern der Pixel verwendet das Programm die pixel_in_farbbereich Funktion, die in einen separaten Programmablaufplan ausgelagert ist. Sie überprüft, ob ein Pixel irgendeinem der gegebenen Farbwerte „ähnelt“, indem sie die Abstände zwischen der Pixelfarbe und allen gegebenen Referenzfarbtönen berechnet. Wenn einer dieser Abstände kleiner ist als max_distanz, dann liegt der Pixel im Farbbereich.
Mithilfe von Pythons eingebauter map Funktion wird pixel_in_farbbereich auf alle in pix_flattened gespeicherten Farbtripel angewandt. So wird das eindimensionale Array in_farbbereich erzeugt, das für jeden Pixel aus pix_flattened am entsprechenden Index angibt, ob er im Farbbereich liegt oder nicht. Ist also Element n aus in_farbbereich gleich False, dann liegt der Pixel, der im Array pix_flattened den Index n hat, nicht im Farbbereich.

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/d7c87c3e-9d80-4316-827a-edc27625b553)

_Im obigen Bild ist der Programmablaufplan zurs pixel_in_farbbereich Funktion (die zu Skript 3 gehört). Die Funktion überprüft, ob das RGB-Farbtripel pixel_farbe einem der Referenz-Farbtöne bzw. Referenz-Farbtripel (die beiden Begriffe werden in der Dokumenta-tion synonym verwendet) ähnelt_

**Laufzeitanalyse**: Die pixel_in_farbbereich Funktion iteriert über die Referenz-Farbtöne. Sie wird für jedes Bildpixel ausgeführt. Das Programm hat somit eine asymptotische Laufzeit von O(n*m); n = Anzahl Bildpixel; m = Anzahl der Referenz-Farbtöne

## Festlegung der Parameter

Um die Menge gegebener Referenz-Farbtöne für Skript 3 zu erhalten, werden zufällig ausge-wählte, über Wald aufgenommene Luftbilder aus den im Rahmen des Projekts aufgenom-menne Luftbildern mit Skript 1 ausgewertet. Etwa 150 Farben aus den Bildern werden mit einem Hilfsprogramm (Hilfsprogramm 1) ausgewählt und in den JSON-Dateien gruento-ne.json und brauntoene.json  gespeichert.
Der Parameter max_distanz wird mit den Kalibrierungsbildern manuell durch Testen kalib-riert (Anpassung des Werts, bis das Programm möglichst optimale Werte ausgibt).

## Erweiterung der Referenz-Farbtöne durch Ergänzen gefundener Farbwerte

Ursprünglich war geplant, zur Optimierung der Referenzmenge gegebener Farbtöne die Aus-wertung mit Skript 3 mehrfach durchzuführen, und nach jedem Auswertungsschritt die Menge der Referenz-Farbtöne durch gefundene Farbtöne, die „nahe“ an den Referenz-Farbtönen lie-gen, zu ergänzen. Dies hat sich nach der Implementierung als nicht sinnvoll erweisen, da die Erweiterung der Referenzmenge gegebener Farbtöne in einigen Testfällen zu unerwünschten Ergebnissen geführt hat, bei denen unpassende Pixel fälschlicherweise als grün / braun klassi-fiziert wurden.

## Beispielausgabe

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/f655874d-bbbc-4e91-b73b-282cc5a7bcb9)

Die grünen Pixel werden im obigen Beispiel korrekt herausgefiltert. Wie bei der Betrachtung der Programmausgaben von Skript 1 bist 3 ins Auge fällt, weichen die Ergebnisse der Skripte für das obige Eingabebild leicht voneinander ab. Dies liegt daran, dass die Skripte andere Vorgehensweisen zum Auswerten der Bilder verwenden. Da die Abweichung nur sehr gering ist (weniger als zwei Prozentpunkte, bezogen auf die absoluten Prozentwerte), ist sie nicht problematisch.

## Anwendbarkeit

Durch Versuchen hat sich herausgestellt, dass Skript 3 nicht zur Auswertung des Grünanteils von über Wiesen aufgenommenen Luftbildern geeignet ist.