Um die Fläche abzuschätzen, die von einem Pixel des Drohnen-Luftbilds dargestellt wird, wird ein Drohnen-Luftbild mit einer Luftaufnahme von Google Maps verglichen. Bei Google Maps Luftaufnahmen ist der Maßstab nämlich immer gegeben. 

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/abe5cfea-1aba-4a9a-98ac-ce0123a1e453)

_Screenshot von Google Maps (Stand: 07.09.2023). Position 7 auf Flugroute 1 ist in der Karte mit dem roten Standortsymbol markiert, der Maßstab ist in der Ecke rechts unten sichtbar._

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/886ecb01-37c4-4031-87a3-5da7582911c8)

_Luftbild vom 16.07.22, Flugroute 1, Position 7_

![image](https://github.com/TimMcCool/JuFo-Drohnenprojekt/assets/53166177/aeba92a7-81e7-4212-a50f-2a5afce27d1f)

_In dieser Grafik wurde das Luftbild vom 16.07.22 manuell in den Google Maps Screenshot integriert, der Maßstab ist in der Ecke rechts unten sichtbar. Ausgehend von dieser Grafik kann nun die vom Luftbild abgedeckte Fläche bestimmt werden._

Das Drohnen-Luftbild wird in die Luftaufnahme von Google Maps integriert, sodass die Strukturen beider Bilder (Bäume, Büsche und Wege) möglichst gut zusammenpassen. Die Seitenlängen des Luftbilds können nun mit dem Maßstab der Google Maps Luftaufnahme bestimmt werden.

Hierfür wird festgelegt, dass der in Google Maps rechts unten abgebildete Abstand von 20 m einer Längeneinheit (LE) entspricht. Durch Abmessen wird festgestellt, dass das integrierte Luftbild ca. 2,46 LE breit ist. Somit hat es eine Breite von 2,46 * 20 m = 49,2 m (horizontale Seitenlänge). Bei einem Seitenverhältnis von 16 : 9 hat das Luftbild eine Höhe von 42,9 m * 9/16 ≈ 24,1 m (vertikale Seitenlänge). Die vom Luftbild abgedeckte Fläche beträgt also ca. 49,2 m * 24,1 m =  1185,72 m².

Das Luftbild hat eine Auflösung 1920 * 1080 Pixeln, es besteht also aus 2 073 600 Pixeln, die alle quadratisch, gleich groß und in einem gleichmäßigen Gitter angeordnet sind. Somit lässt sich berechnen, dass jeder Bildpixel eine Fläche von ca. (1185,72 m²)/(2 073 600) ≈ 0,00057182 m² abdeckt.
Alle Luftbilder wurden aus nahezu derselben Flughöhe aufgenommen (siehe Seite *Flugroute*), wobei der unebene Grund des Fluggebiets berücksichtigt wurde. Daher lässt sich sagen, dass das obige Ergebnis näherungsweise für alle Luftbilder gilt.
