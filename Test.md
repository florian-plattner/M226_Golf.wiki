## Testfall 1
Wir testen das Bewegen vom Spieler. Der Spieler solle sich in alle Himmelsrichtungen bewegen können.
Also sollte sich der Spieler nach Norden, Osten, Süden und Westen bewegen. 

| Eingabe       | Ausgabe            | Erwartetes Resultat  | Gültigkeit  |
| ------------- |:------------------:| --------------------:|:-----------:|
| 'Walk south'  | '' (Keine Ausgabe) | '' (Keine Ausgabe)   | OK          |
| 'Walk north'  | '' (Keine Ausgabe) | '' (Keine Ausgabe)   | OK          |
| 'Walk east'   | '' (Keine Ausgabe) | '' (Keine Ausgabe)   | OK          |
| 'Walk west'   | '' (Keine Ausgabe) | '' (Keine Ausgabe)   | OK          |

***

## Testfall 2
Wir bewegen uns gegen eine Wand. Das sollte nicht möglich sein und wir sollten eine Ausgabe erhalten.

| Eingabe       | Ausgabe                  | Erwartetes Resultat      | Gültigkeit  |
| ------------- |:------------------------:| ------------------------:|:-----------:|
| 'Walk south'  | 'A wall is in your way!' | 'A wall is in your way!' | OK          |
| 'Walk north'  | 'A wall is in your way!' | 'A wall is in your way!' | OK          |
| 'Walk east'   | 'A wall is in your way!' | 'A wall is in your way!' | OK          |
| 'Walk west'   | 'A wall is in your way!' | 'A wall is in your way!' | OK          |

***

## Testfall 3
Wir stossen auf einen Ork. Wir sollten danach eine Ausgabe erhalten, dass diese im Weg ist.

| Eingabe       | Ausgabe                  | Erwartetes Resultat      | Gültigkeit  |
| ------------- |:------------------------:| ------------------------:|:-----------:|
| 'Walk south'  | 'An ork is in your way!' | 'An ork is in your way!' | OK          |
| 'Walk north'  | 'An ork is in your way!' | 'An ork is in your way!' | OK          |
| 'Walk east'   | 'An ork is in your way!' | 'An ork is in your way!' | OK          |
| 'Walk west'   | 'An ork is in your way!' | 'An ork is in your way!' | OK          |

***

## Testfall 4
Hier führen wir den 'Attack' aus. Dabei haben wir keinen Ork in der nähe. Also sollten wir eine Ausgabe bekommen.

| Eingabe         | Ausgabe                    | Erwartetes Resultat        | Gültigkeit  |
| --------------- |:--------------------------:| --------------------------:|:-----------:|
| 'Attack south'  | 'You didn't hit anything!' | 'You didn't hit anything!' | OK          |
| 'Attack north'  | 'You didn't hit anything!' | 'You didn't hit anything!' | OK          |
| 'Attack east'   | 'You didn't hit anything!' | 'You didn't hit anything!' | OK          |
| 'Attack west'   | 'You didn't hit anything!' | 'You didn't hit anything!' | OK          |