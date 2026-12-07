# Was ist unter Klemmenspannung und Knotenspannung gemeint? (Lunze II, Aufgabe 2.4)

Klemmenspannung ist die Spannung an den Ausgangsklemmen des Generators im Kraftwerk, vor dem Transformator. Knotenspannung ist die Spannung am Einspeiseknoten des Netzes, hinter dem Transformator. Sie ist die eigentliche Regelgröße $y_1(t)$.


## 1. Klemmenspannung

- Spannung an den Generatorklemmen (Synchronmaschine), *vor* dem Transformator.
- Wird vom **Klemmenspannungsregler** (unterlagerter Regler, gestrichelter Kasten in der Abbildung) über die Erregung des Generators geregelt.
- Ihr Sollwert ist die Stellgröße $u_1(t)$ des überlagerten Knotenspannungsreglers.


## 2. Knotenspannung

- Spannung am Einspeiseknoten, an dem das Kraftwerk über den Transformator ans Verbundnetz angeschlossen ist.
- Regelgröße $y_1(t)$ der Aufgabe.
- Sollwert $w_1(t)$ stammt aus der Lastflussberechnung, sodass sich im Netz der gewünschte Lastfluss einstellt.


## 3. Zusammenhang (Kaskadenregelung)

$$w_1 \;\xrightarrow{\text{Knotenspannungsregler}}\; u_1 = \text{Sollwert der Klemmenspannung} \;\xrightarrow{\text{Klemmenspannungsregler}}\; \text{Erregung} \;\to\; \text{Generator} \;\to\; \text{Transformator} \;\to\; y_1$$

- Der Knotenspannungsregler (außen) ist langsamer. Er legt fest, welche Klemmenspannung nötig ist, damit die Knotenspannung stimmt.
- Der Klemmenspannungsregler (innen) ist schneller. Er regelt auf diesen Sollwert und fängt Störungen am Generator ab.
- Zwischen beiden liegt der Transformator. Die Knotenspannung hängt daher auch vom Spannungsabfall am Transformator und von der Netzbelastung ab. Deshalb reicht es nicht, nur die Klemmenspannung zu regeln.
- Die Kopplung über das Netz ($N$ Teilsysteme) macht das Problem zu einem Mehrgrößensystem: Die Knotenspannungen beeinflussen sich gegenseitig.

Physikalisch wird die Spannung hier über die **Blindleistung** gesteuert. Höhere Erregung liefert mehr Blindleistung und hebt die Spannung an.
