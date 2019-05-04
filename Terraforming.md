**But** : Définir la manière de générer le relief, si possible compatible avec les océans après :)

- le terrain est une grille dont chacun des carrés a les attributs suivants :
1. Altitude

- Quand on élève/abaisse une zone :

L'élévation peut être aléatoirement de type :
* **ponctuelle** : ne concerne que le carré choisi,
* **plateau** : plusieurs carrés d'une surface définie garderont la même altitude
* **linéaire** : plusieurs carrés sur une ligne brisée définie garderont la même altitude

Les carrés adjacents suivent la modification d'altitude mais avec une amplitude moindre
mon altitude = mon altitude + (entre 30% et 80%) de la nouvelle altitude de mon voisin