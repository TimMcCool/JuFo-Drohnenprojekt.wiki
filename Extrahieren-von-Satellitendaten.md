Der Sentinel-2 Satellit liefert für jeden Ort der Welt Daten zur Überwachung von Vegetation, Wasserbedeckung etc. und visualisiert diese in Kartendarstellungen, die auf der Webseite des Sentinel Hub öffentlich zugänglich sind [51]. Eine Suchfunktion ermöglicht es, die Karte an einer bestimmten Position (Longitude, Latitude) aufzurufen.

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/f7c63824-fc98-4fc3-8948-1d1eb58190e9)
_Screenshot der Webseite des Sentinel Hub_

Folgende für das Projekt interessante Kartendarstellungen werden bereitsgestellt [51]:
-	Sichtbares Licht („True color composite“),
-	Falschfarbenkomposition („False color composite“),
-	Highlight Optimized Natural Color (lt. Webseite eine verbesserte Darstellung natürlicher Farben),
-	NDVI (Normalized Difference Vegetation Index): Quantifiziert grüne Vegetation, wird mit einer angegebenen Farbskala auf der Karte dargestellt. Wertebereich: [-1;1],
-	NDMI (Normalized Difference Moisture Index): Beschreibt den Wassergehalt der Vege-tation, wird mit einer angegebenen Farbskala auf der Karte dargestellt,
-	NDWI (Normalized Difference Water Index): Beschreibt den Wassergehalt der Fläche, wird mit einer angegebenen Farbskala auf der Karte dargestellt.
Die Daten werden mit einer räumlichen Auflösung von 10 m bis 50 m (von Darstellung zu Darstellung unterschiedlich) bereitgestellt. Wegen der ungenauen Auflösung ist eine Ver-knüpfung von Satellit- und Drohnenbildern nicht sinnvoll (Ein Drohnenbild deckt jeweils nur einen Bereich 49,2 m * 24,1 m ab). Eine Verknüpfung beider Bilder wird auch dadurch er-schwert, dass die Drohnenbilder nicht alle nordausgerichtet sind, sondern unterschiedliche Ausrichtungen haben.
Die Satellitendaten können sinnvoll zur Suche nach Korrelationen genutzt werden, wenn statt einzelnen Positionen das gesamte Gebiet, in dem die Drohnenflüge durchgeführt werden, be-trachtet wird. Es werden hierfür zunächst zwei rechteckige Gebiete („Fluggebiete“) festgelegt, die jeweils eine der beiden Flugrouten abdecken (siehe Anhang, Kap. 9.2). Für die definierten Fluggebiete wird anschließend zu jedem Tag, an dem eine Aufnahme durchgeführt wurde, der durchschnittliche NDVI, NDMI und NDWI bestimmt.

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/f03e09c9-9d36-4cf7-902c-0b77dc5f6c78)
_Farbskala der NDVI-Karte (Screenshot) _

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/88e7ca12-c9d7-43c4-a60d-06602cf182fb)
_Angepasste NDVI-Farbskala, auf der die Werte des Bereichs [-1; 1] gleichmäßig verteilt sind_

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/2b85f2ef-bf47-43b1-9f73-c4ca6100246e)
_Farbskala der NDMI-Karte (Screenshot) _

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/53668bd2-2ecd-4526-803d-401b05b5851b)
_Angepasste NDMI-Farbskala, auf der die Werte des relevanten Be-reichs [-0,032; 0,032] gleichmä-ßig verteilt sind_

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/68b474d8-5977-4247-8fad-b4f5e30f313d)
_Farbskala der NDWI-Karte. Die Werte sind hier bereits gleichmäßig verteilt._

Folgendermaßen kann für ein Fluggebiet der durchschnittliche NDVI bestimmt werden:
1.	Der dem Fluggebiet entsprechende Bereich wird aus der NDVI-Kartendarstellung der Sentinel-2 Webseite entnommen und als Bild gespeichert.
2.	Die auf der Webseite abgebildete NDVI-Farbskala (siehe Abb. 26) wird zunächst mit ei-nem Bildbearbeitungsprogramm so angepasst, dass auf ihr die Werte gleichmäßig verteilt sind (siehe Abb. 27). Die angepasste Farbskala wird mit Hilfsprogramm 2 eingelesen, die RGB-Werte der Skala werden in 100 Abstufungen in einer JSON-Datei gespeichert.
3.	Mit Hilfsprogramm 3, das eigentlich für das Berechnen der Temperaturen eines Wärme-bilds zuständig ist, werden nun die exakten NDVI für jeden Pixel des in Schritt 1 gespei-cherten Bilds bestimmt. Das Programm gibt ein mit den NDVI-Werten beschriebenes Bild sowie den durchschnittlichen NDVI-Wert aus.
Zum Bestimmen des durchschnittlichen NDMI oder NDWI kann mit der entsprechenden Kar-tendarstellung und Farbskala dasselbe Vorgehen angewendet werden. Der bestimmte Durch-schnitts-NDVI / NDMI / NDWI kann auf Korrelationen mit den Auswertungsergebnissen der Skripte (durchschnittl. Grünanteil, Braunanteil und Waldanteil) untersucht werden.
