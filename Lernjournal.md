## 20.01.2017

Ich hatte Probleme das UML Diagramm in Form von einer SVG Datei zu der Github wiki hinzuzufügen. Es stellte sich dann hinaus, dass in Github wikis nur SVGs erlaubt sind, welche von externen Seiten geladen werden. Deshalb musste ich einen gh-pages Branch erstellen und die SVG Datei dort hochladen. Bei dem Github Wiki und dem normalen Repository werden die SVGs nur als Plaintext xml dargestellt, Github pages ist hier die einzige Ausnahme.


## 23.01.2017

Heute habe ich die Klassen vom UML implementiert, wobei mir noch ein paar Fehler im UML aufgefallen sind. Ich machte auch noch einige Änderungen am Konzept gemacht, beispielsweise gibt es jetzt kein InputListener Interface mehr, denn Player ist sowieso die einzige Klasse, welche es benutzte und der Input sowieso Player spezifisch.


## 27.01.2017

Es war geplant einen look around Command in das Spiel einzubauen, dieser sollte die Umgebung vom Spieler ausgeben. Um das wollten wir, dass nur das gezeigt wird, was von der Position des Spielers sichtbar ist. Meine erste Idee war es die Winkel der Kanten aller Objekte zu vergleichen und damit herauszufinden welche Objekte hintereinander liegen. Dies war jedoch schlussendlich komplexer als ich zuerst dachte unteranderem weil es dafür Lists mit den Winkeln von allen Objekten braucht.


## 31.01:2017

Ich habe eine verbesserte Variante vom look around Command erstellt. In dieser Version wird bestimmt ob etwas sichtbar ist indem Pixel Linien in alle Richtungen gezogen werden.