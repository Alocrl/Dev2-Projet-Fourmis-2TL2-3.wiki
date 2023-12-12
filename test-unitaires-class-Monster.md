Voici l'explication et les liens vers mes test unitaires

- __Le fichier avec la class Monster :__  [ici](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/blob/9d2b0a6295dd753cb471bfd88685187a45f84e3b/libs/monster_generator.py)
- __Le fichier avec les test unitaire :__ [ici](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/blob/9d2b0a6295dd753cb471bfd88685187a45f84e3b/tests/test_monster_generator.py)
- __L'Excel reprenant les test unitaire :__ [ici](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/blob/9d2b0a6295dd753cb471bfd88685187a45f84e3b/tests/test_Monster%20_generator.xlsx)


Bilan des test :
Lors de la conception de mes tests, j'ai pu remarquer que mon code présentait effectivement quelques soucis. Par exemple, dans la méthode _every_day_life()_, avait un soucis avec la suppression d'un monstre dans une liste avec _.remove _ . C'est pourquoi je l'ai remplacer par _.pop()_. Par ailleurs, j'ai également compris que la prochaine fois que je programmerai des classes, je ne devrais pas hésiter à plus diviser le code en utilisant davantage de méthodes. En tout cas, surtout à simplifier le code dans les grandes fonctions et à les répartir dans des fonctions plus petites. Par exemple, ma méthode _every_day_life()_ fait trop de choses, alors que d'autres méthodes liées n'en font pas assez. Je devrais, par exemple, déplacer certains "if" dans les sous-méthodes.

Par ailleurs, d'un point de vue de la couverture de code, j'ai obtenu un 'score' de 91%. Il n'est pas à 100% en raison de la méthode _every_day_life()_, où j'ai pris soin de ne pas exécuter certains "if" afin de pouvoir exécuter mes test sans aléatoire. Ces conditions étaient basées sur un tirage aléatoire qui n'aurait pas pu être testé, c'est pourquoi j'utilise des valeurs aléatoires prédéfinie pour les empêcher d'exécuter le contenu qu'il y a dans les "if".