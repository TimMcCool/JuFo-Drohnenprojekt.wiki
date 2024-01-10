**Auf den Bereich des Wärmebilds zugeschnittenes Luftbild (aus Schritt 1 hervorge-hend):**

f(xf, yf) beschreibt das RGB-Farbtripel des (zugeschnittenen) Luftbild-Pixels an der Position (xf, yf)
xf ∈ [1; 1360],  yf ∈ [1; 1020]

**Skaliertes Wärmebild (aus Schritt 2 hervorgehend):**

g(xg, yg) beschreibt das RGB-Farbtripel des (skalierten) Wärmebild-Pixels an der
Position (xg, yg)
xg ∈ [1; 1360],  yg ∈ [1; 1020]

**Verknüpfung Luftbild-Wärmebild:**

h(xh, yh) beschreibt das RGB-Farbtripel des Pixels der Verknüpfung beider Bilder an der Po-sition (xh, yh)
xh ∈ [1; 1360], yh ∈ [1; 1020]

**Für die Verknüpfung mit Alpha-Komposition gilt:**

alpha = 0,5 (Transparenz des Wärmebilds)
h(xh, yh) = g(xh, yh) * alpha + f(xh, yh) * (1 – alpha)

**Für die Verknüpfung mit Kanalbasierter Überlagerung gilt:**

h(xh, yh) = R-Wert und G-Wert von g(xh, yh), B-Wert von f(xh, yh)

**Für die Verknüpfung mit Difference Blending gilt:**

h(xh, yh) = abs( g(xh, yh)) - f(xh, yh) )
