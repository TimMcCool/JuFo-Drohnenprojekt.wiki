**Fehler und Unregelmäßigkeiten in den Eingabedaten:**
In den Eingabedaten kommen einige fehlerhaft aufgenommene Luftbilder vor, bei denen die Farben ungewöhnlich bläulich sind, was die Auswertung beeinflusst (die bläulichen Pflanzen-grüntöne werden nicht als Pflanzengrün erkannt):

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/19f32de5-f1fd-4b6e-a543-9d4d14635fd2)

Außerdem werden die Ergebnisse dadurch beeinflusst, dass nicht alle Eingabebilder nicht alle nordausgerichtet sind, sondern verschiedene Ausrichtungen haben.

**Skript 1 bis 3:**
Das Auswerten von über Wiesen aufgenommenen Bildern funktioniert mit Skript 3 nicht, wie folgendes Beispiel zeigt (das Gras wird nicht als grüne Vegetation erkannt):

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/a82f7490-e4a0-426c-ad29-c9f658c8d9fa)

_ Skript 1 bis 3 bei der Erkennung von Wiesen (als grüne Vegetation klassifizierte Bereiche sind in den Ausgabebildern weiß eingefärbt) _

Damit Skript 3 auch Wiesen als grüne Vegetation erkennt, müsste man ihm allgemein mehr Referenzfarbtöne und insbesondere mehr Referenzfarbtöne von grünen Wiesen geben, was aber zur Folge hätte, dass das Skript länger zum Ausführen braucht.
Die Listen mit Referenzfarbtönen, die Skript 3 gegeben werden, sind nur durch die Auswer-tung der im Rahmen des Projekts gemachten Luftbilder entstanden. Es besteht daher die Ge-fahr, dass Skript 3 bei zu anderen Jahreszeiten oder über anderen Waldtypen aufgenommen Luftbildern nicht zur korrekten Auswertung in der Lage ist.

**Skript 4 bis 6:**

Die Auswertung der auf Flugroute 1 aufgenommenen Wärmebilder funktioniert nicht immer präzise. Besonders die Auswertung mit Skript 6 (k-Means Clustering) liefert bei manchen Bildern unerwünschte Ergebnisse:

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/22ee00d3-8d98-4e25-9eba-1a0ee83e2d8a)

_ Inkorrektes Ergebnis von Skript 6 für ein Wärmebild der Flugroute 1 (als bewaldet klassifizierte Bereiche sind in den Ausgabebildern weiß eingefärbt) _

Im Schatten liegende Bereiche strahlen weniger Wärme ab und werden daher von Skript 4 bis 6 bei manchen Aufnahmen fälschlicherweise als Waldgebiete klassifiziert:

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/fe7851d4-d556-4871-820c-9858870025ba)

Bei den Datensätzen vom 22.10.2022 und vom 23.03.2023 konnten nur Skript 4 und Skript 6 zum Auswerten verwendet werden, da bei der Aufnahme der Wärmebilder der von der Farb-skala abgedeckte Temperaturbereich eingestellt wurde. Die Auswertungsergebnisse von Skript 4 und Skript 6 haben für diese Datensätze eine hohe Standardabweichung (ca. 30 %). Dies liegt daran, dass die Auswertung von solchen Wärmebildern nicht so präzise abläuft, da der Kontrast Unterschiede zwischen kalten und starken Bereichen auf den Wärmebildern nicht so deutlich ist.

**Unrealistische Ergebnisse einzelner Skripte:**

Teilweise kommt es vor, dass ein oder mehrere Skripte aus anderen Gründen nicht dazu in der Lage sind, ein realistisches Ergebnis für ein Bild zu ermitteln und ein falsches Ergebnis ermitteln, dass sich deutlich vom richtigen Ergebnis abhebt. Da i.d.R. nur ein Skript betroffen ist und die anderen Skripte ordnungsgemäß funktionieren, wird dieses falsche Ergebnis etwas ausgeglichen, dass in der Ergebnisdiskussion der Mittelwert über alle verwendeten Auswertungsmethoden verwendet wird.