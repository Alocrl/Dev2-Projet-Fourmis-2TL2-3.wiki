* Titre : Test Unitaire class Supply 
* Prénom : Maxime
* Nom : Malpica Arana
* Matricule : HE202259

Voici mes tests unitaires réalisés sur la class Supply du projet de groupe.

Voici un listing des méthodes de la class Supply testé : 
- __init__
- check_supply
- del_food
- add_food
- all_supply
- all_type_in_supply
- __str__

Voici quelque lien menant vers les différents fichiers :
- le fichier des tests unitaires [ici](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/blob/maxime_test_unitaire_class_Supply/tests/test_supply_generator.py)
- le fichier contenant la class Supply [ici](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/blob/maxime_test_unitaire_class_Supply/libs/supply_generator.py)
- le fichier Excel [ici](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/blob/maxime_test_unitaire_class_Supply/tests/tableau_test_supply_generator.xlsx)

Concernant les tests effectués, ceux-ci sont réalisés avec unittest et coverage afin de pouvoir mesurer la couverture de code. 

Bilan des tests : J'ai obtenu un résultat global de 81%. Le pourcentage peut-être justifié notamment car il y a une fonctions et l'ajout d'un fichier json externe à la class Supply qui ne sont pas testées.
J'ai dû aussi traiter différents cas aléatoires, notamment avec la méthode add_food. Celle-ci prend en paramètre un nombre d'aliments à ajouter et choisit ensuite aléatoirement les aliments à ajouter (cela peut même être un aliment déjà dans la classe). Donc, pour tester cette classe, j'ai utilisé un assertNotEqual qui compare la class avant la méthode et après l'utilisation de la méthode. Si celles-ci sont différentes, alors c'est que l'ajout a bien été effectué.

![image](https://github.com/Alocrl/Dev2-Projet-Fourmis-2TL2-3/assets/147186523/8cdc6e38-09c4-43d0-80a2-3f62f14955b0)


Voici une vidéo qui présente ces tests : [ici](https://ephec-my.sharepoint.com/personal/he202259_students_ephec_be/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fhe202259%5Fstudents%5Fephec%5Fbe%2FDocuments%2FTest%20Unitaire%20Class%20Supply&view=0)
 