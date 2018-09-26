## Tetros
Tetro-Steine können aus einer Datei ausgelesen werden. Daraufhin werden sie in der rechten Seite angezeigt, von wo aus sie vom Spieler auf das Spielfeld gezogen werden. Auf dem Spielfeld wiederum kann der **Spieler** und einige **Gegner** diese Tetros benutzen, um sich auf sonst unbegehbarem Boden zu bewegen.
***
## Spieler
Der Spieler kann durch die Tastatur mit den Tasten W-A-S-D bewegt werden. Er kann sich hauptsächlich auf den vorher gelegten Objekten bewegen. Der Spieler kann eine **Waffe** halten, mit der er Gegner angreifen und töten kann.
***
## Gegner
Der Gegner besitzt einen aktiven und einen passiven Modus. Im passiven Modus sucht er sich ein zufälliges Feld aus, und bewegt sich auf kürzestem Weg zu diesem Feld. Wenn der Gegner aus einem **Spawner** entstanden ist, sucht er sich immer ein Feld im Einzugsbereich des **Spawner**s als nächstes Ziel.
***
## Spawner
Mit dem Spawner können Gegner in die Welt gesetzt werden. Es können sowohl globale als auch lokale Spawner erzeugt werden. Erstere erzeugen zufällig Gegner an beliebiger Stelle, während letztere einen festgelegten Einflussbereich haben, in dem die **Gegner** gespawnt werden und in dem sie im passiven Modus auch bleiben. Der Spawner überschreitet nie einen Maximalwert an gleichzeitig lebenden, von ihm erzeugten Gegnern.
***
## Level
Level werden in einer externen Datei gespeichert. Sie halten alle Informationen, die für ein Spiel erforderlich sind:
* Die zur Verfügung stehenden Arten von **Tetro**s
* Die Größe der Welt
* Die angezeigte Größe eines Feldes
* Die Art des **Feld**es an jeder Stelle der Welt
* Die Position des **Spieler**s
* Eine Liste aller **Item**s
***
... und noch mehr