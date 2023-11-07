# Simulation de Colonie de Fourmis 

 

Par : Maxime Malpica Arana, Aloïs Charlier et Gaëtan Carbonnelle le 07/11/2023

 
##     Introduction

Un musée a récemment contacté notre équipe pour enrichir l'expérience de ses visiteurs. Cette nouvelle expérience consiste en une interaction fascinante avec une fourmilière. Les visiteurs auront le privilège de choisir la situation initiale de la fourmilière, puis d'observer et étudier son évolution au fil du temps. Cette expérience promet d'être éducative et captivante, offrant aux visiteurs un regard unique sur le monde des fourmis..

##     Présentation du client 

Le client est un musée spécifiquement dédié à la découverte et à la compréhension des fourmis. 

 

##     Contexte  

Le client nous contacte car il souhaite ajouter de nouvelles fonctionnalités pour son musée. Il pense notamment embellir l'expérience de ses visiteurs et donc proposer un logiciel interactif permettant de simuler les comportements d'une fourmilière. 
 

##     Objectif  

L'objectif du projet est de proposer aux utilisateurs une manière de voir comment les fourmis vont se comporter selon un environnement défini par leurs propres soins. L'utilisateur utilisera donc une interface graphique intuitive afin de pouvoir interagir avec la fourmilière. 

##     Cible / Utilisateurs   

Les utilisateurs seront principalement les visiteurs du musée. C'est donc un public assez vaste en termes d’âge et d’aisance numérique.  
La cible principale est un utilisateur qui souhaite observer le comportement d’une fourmilière en fonction de différents paramètres. 
 

##     Fonctionnalité  

 

1.   Des paramètres d’entré 

Descriptions : Le programme doit être capable de recevoir des paramètres d'entrée pour définir la situation initiale. Ces paramètres comprennent la quantité de nourriture initiale dans l'environnement, le nombre de colonies, le nombre de fourmis par colonies, et la quantité de nourriture qui sera introduite chaque jour.

Importance : haute 

 

2.   Des statistiques 

Descriptions : Lorsque le programme est en cours d'exécution, une interface sera présente pour afficher en temps réel toutes les statistiques relatives à l'évolution de la fourmilière.  
Ces statistiques seront ventilées par colonies et comprendront : le nombre de fourmis vivantes/mortes/total par colonie, le nombre d'ouvrières par colonie, le nombre de soldats par colonie, la quantité de nourriture en réserve dans la fourmilière, avec une indication entre parenthèses du taux de consommation quotidienne en moyenne, le nombre de larves par colonie et le nombre de fourmis mortes par colonie. 
De plus, ces statistiques globales seront affichées : la quantité totale de nourriture restante, le jour en cours et le nombre total de fourmis depuis le début (incluant les mortes et les vivantes). 
Toutes ces statistiques seront accompagnées d'une flèche indiquant si la valeur augmente ou diminue. 

Importance : haute 

 
3.   Plusieurs types de fourmis

Descriptions : L'un des choix cruciaux lors de la création des fourmilières concerne la sélection du type de fourmis. Il est essentiel de pouvoir choisir parmi tous les types de fourmis disponibles, en tenant compte de leurs caractéristiques, car cela aura un impact significatif sur le déroulement du programme. 

Importance : haute

4.   Hiérarchie d’une fourmilière  

Descriptions : Chaque fourmilière comportera quatres types de fourmis distincts dans sa colonie : 

- Les ouvrières : Les ouvrières se déplacent à l'intérieur et à l'extérieur de la fourmilière, creusent des galeries, cherchent de la nourriture et la transportent à l'intérieur de la fourmilière.(La durée de vie d'une ouvrière dépend de son type de fourmis.) 

- Les soldats : Les soldats sont principalement chargés de la défense de la fourmilière contre d'autres insectes ou fourmilières. Ils passent la majorité de leur temps à l'intérieur de la fourmilière, ils peuvent également effectuer des sorties occasionnelles à l'extérieur. Leur principal rôle est de surveiller l'entrée pour empêcher toute intrusion. (La durée de vie d'un soldat dépend de son type de fourmis.) 

- La reine : La reine est responsable de la ponte d'œufs à un rythme dépendant de son type de fourmis. En cas de décès de la reine, la colonie sera privée de nouvelles larves et sera vouée à périr. (La durée de vie d'une reine dépend de son type de fourmis.) 

- Les larves : Les larves sont stockées dans une zone spécifique à l'intérieur de la fourmilière. Elles sont essentielles pour la reproduction des fourmis et éclosent après un certain nombre de jours, qui varie en fonction de leur type de fourmis 

Importance : haute  

5.    Une interface 

Descriptions : Lors du lancement du programme, une fenêtre s'ouvrira en plein écran, affichant une interface graphique représentant la ou les fourmilières en 2D. Sur cette interface graphique, les fourmis seront visibles en train de se déplacer et de construire leurs galeries. L'écran comportera des zones distinctes pour la reine, la nourriture, et les larves. En cas de plusieurs fourmilières, l'écran se divisera automatiquement en parts égales en fonction du nombre de fourmilières. Les tailles des fourmis seront : 
- Une ouvrière aura la taille de 1/1000eme de l’espace réserver à la fourmilière sur l’écran.
- Un soldat aura la taille de 2/1000eme de l’espace réserver à la fourmilière sur l’écran.
- Une reine aura la taille de 5/1000eme de l’espace réserver à la fourmilière sur l’écran.
- Les larves auront la taille de 0.5/1000eme de l’espace réserver à la fourmilière sur l’écran.
- Les galeries auront la taille de 5/1000eme de l’espace réserver à la fourmilière sur l’écran.

Importance : moyenne 

6.   Une notion de temps 

Descriptions : Le temps est une notion cruciale dans notre programme, car il peut être accéléré, ralenti, voire complètement arrêté. Le temps est mesuré en jours, et à chaque nouveau jour, la colonie mettra à jour le nombre de fourmis vivantes et la quantité de nourriture disponible.

Importance : haute 
 
7.   Des interactions entre les fourmis 

Descriptions : Une intelligence artificielle (IA) sera utilisée dans le but de contrôler les interactions des fourmis avec leur environnement. Cette IA permettra à la fourmilière de se développer de manière autonome en définissant ses propres actions. L'IA sera préalablement entraînée pour gérer une fourmilière. Chaque nouvelle fourmilière créée aura initialement la même IA, mais évoluera ensuite de manière unique dans chaque fourmilière. L'IA précisera les actions que chaque fourmi doit entreprendre en fonction de ce qu'elle estime être la meilleure décision. 

L'implémentation de cette IA rendra chaque simulation unique et produira des résultats beaucoup plus proches de la réalité grâce à un programme non déterministe. Cela permettra, lors de multiples tests avec les mêmes données d'entrée, d'obtenir une moyenne de résultats plus fiables. 

Importance : faible 

 

8.   Des interactions 

Descriptions : Une des caractéristiques distinctives de ce programme est sa capacité à permettre des modifications en temps réel de la simulation. Cela signifie qu'à tout moment, nous pouvons décider de modifier les valeurs actuelles, telles que la quantité de nourriture disponible, le nombre de fourmis vivantes, le nombre de colonies, et même la survie de la reine. Ces interactions se feront en utilisant des touches préalablement définies sur le clavier. 

Importance : moyenne 

 

9.   Un système de combats 

Descriptions : En raison de la possibilité d'accueillir plusieurs colonies dans le programme, il est possible que lors de leurs rencontres, elles se livrent à des combats jusqu'à la mort. Plus précisément, l'IA implantée dans chaque fourmilière sera en mesure de décider, en fonction de l'état de sa propre colonie et de celle de l'adversaire, si elle doit attaquer avec ses soldats. Le résultat du combat est déterminé par le hasard, mais il est fortement influencé par les caractéristiques de chaque type de fourmi et le nombre de soldats présents aux alentours. 
Bien entendu, une IA peut également ordonner à ses soldats d'arrêter l'attaque et de retourner à la fourmilière 

Importance : moyenne 

 

##     Contraintes  

Contraintes techniques : Le logiciel doit être codé en Python et doit être compatible pour une utilisation sur ordinateur. 

Contraintes de temps : le MVP doit être disponible la semaine du 26 octobre 2023, et en ce qui concerne la réalisation du projet fini, nous avons convenu d'un délai de 18 semaines à partir du 23 octobre 2023. 

 

##     Enveloppe budgétaire  

Durant 18 semaines, tous les développeurs devront être rémunérés à la somme de 13€ par heure de travail. Nous avons prévu une durée de 20 heures de travail par semaine, ce qui totalise 14 040€ pour le budget des salaires.  

Et donc, hormis le budget prévu pour les salaires, ce sont en réalité les seuls coûts à prévoir pour la conception de ce logiciel. 
 

##     Gestion de projet  

Ce programme sera développé par une équipe de trois personnes : Maxime Malpica Arana, Aloïs Charlier et Gaëtan Carbonnelle, en suivant une méthodologie de sprint hebdomadaire. L'équipe tiendra régulièrement des réunions de suivi avec le client pour définir les objectifs à venir et faire le point sur l'avancement du projet 

 

##     Validation du Project  

Pour la validation du projet jusqu'à son produit final, il est essentiel que toutes les fonctionnalités mentionnées précédemment soient intégrées. De plus, l'ajout de nouvelles fonctionnalités plus petites est envisageable, mais il doit être effectué de manière réfléchie pour éviter une surcharge du travail au programmeur ou des dépassements de budget. Le produit final doit également être conçu de manière à être convivial, afin que le commun des mortels puisse l'utiliser aisément.  

 

##     Prototype / MVP 

Le prototype consistera en une simulation de fourmilière en ligne de commande en Python. L'utilisateur pourra observer l'évolution de la fourmilière en fonction du nombre de fourmis et de la quantité de nourriture attribuée sur un certain nombre de jours. L'initialisation de la fourmilière inclura le choix du nombre initial de fourmis, la quantité initiale de nourriture et le nombre de jour de la fourmilière. Le programme affichera les données de chaques jours écoulés et fera un compte rendu du nombre de fourmis et de nourriture restantes à la fin de la période demandée.
 

 
