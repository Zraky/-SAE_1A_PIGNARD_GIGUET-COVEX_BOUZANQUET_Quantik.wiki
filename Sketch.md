# Voici les différents sketch de notre jeu QUARTLI

## Page : Accueil

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/quartli_sketch.jpg)

Quand l'utilisateur lance l'application, il arrive en premier sur cette page. Différentes options lui sont offertes.
Il peut :
* lancer une partie avec le bouton : "JOUER" ;
* consulter l'historique des partie jouées avec le bouton : "HISTORIQUE" ;
* quitter le jeu avec le bouton : "QUITTER" ;
* consulter la règle avec le bouton : "RÈGLE" ;
* modifier les paramètres avec le bouton : "PARAMÈTRES" ;
* consulter les crédits avec le bouton : "CRÉDIT".

Toutes les action que l'utilisateur peut réaliser sur cette page le dirigent vers une autre page.


## Jouer :
L'utilisateur peut choisir de jouer contre un autre joueur ou de jouer contre un robot, à gauche en dessous du bouton : "MENU". Ces deux boutons sont liés, l'un des deux est toujours sélectionné, mais les deux ne sont jamais sélectionnés en même temps.

### Jouer Joueur contre Joueur

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/jouer_jcj_sketch.jpg)

L'utilisateur a le choix entre trois principales actions :
* aller au menu, il retourne sur la page d'**accueil** ;
* changer le mode de jeu, ici l'utilisateur est dans le mode : "JOUEUR VS JOUEUR" ; il peut le changer en sélectionnant le bouton : "JOUEUR VS ROBOT" ;
* lancer la partie, impliquant que les utilisateurs ont inséré un pseudonyme et choisi une couleur de pièce en cochant les cases prévues à cet effet pour chaque joueur. Les deux joueurs ne peuvent pas avoir la même couleur, la case au milieu de l'écran sert à choisir aléatoirement leur couleur.

### Jouer Joueur contre Robot

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/jouer_jcr_sketch.jpg)

L'utilisateur a le choix entre trois principales actions :
* aller au menu, Il retourne sur la page d'**accueil** ;
* changer le mode de jeu, ici l'utilisateur est dans le mode "JOUEUR VS ROBOT" ; il peut le changer en sélectionnant le bouton "JOUEUR VS JOUEUR" ;
* lancer la partie, impliquant que l'utilisateur a inséré un pseudonyme et choisi une couleur avec les cases prévues à cet effet.

## Page : Partie

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/partie_sketch.jpg)

Au milieu de la page est affiché le plateau de jeu.
En haut au milieu de la page est affiché le nom du joueur qui doit jouer.
En haut à gauche de la page est affiché le temps écoulé depuis le début de la partie.
En haut à droite de la page est affiché un bouton menu qui dirige sur la page d'**accueil**.
Dans les colonnes de droite et de gauche se trouvent les pseudonymes des deux adversaires, et au-dessous, leurs pièces ainsi que le nombre de chaque pièce qu'il leur reste à jouer.

## Page : Fin de la partie

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/fin_de_partie_sketch.jpg)

Cette page apparait automatiquement à la victoire d'un joueur.
Sur cette page, l'utilisateur peut réaliser plusieurs actions : 
* aller au menu, à la page d'**accueil** ;
* appuyer sur le bouton : "REVANCHE" ; impliquant que les joueurs utilisent les mêmes pseudonymes, que les couleurs sont inversées et que le joueur qui a joué en second à la partie précédente commence à la nouvelle partie.
* appuyer sur le bouton : "NOUVELLE PARTIE" ; dirigeant vers la page d'initialisation d'une partie.

## Page : Historique

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/historique_sketch.jpg)

Dans cette page, l'utilisateur peut réaliser plusieurs actions :
* aller au menu, à la page d'**accueil** ;
* consulter des parties ;
* consulter les parties d'un joueur, en entrant le pseudonyme du joueur dont l'utilisateur veut consulter les parties dans le champ : "RECHERCHER UN JOUEUR" ;
* consulter le classement de tous les joueurs avec le bouton : "GLOBAL", qui est le bouton sélectionné par défaut parmi les boutons à gauche de l'écran (sans prendre en compte le bouton menu) ;
* sélectionner les parties qu'il veut voir dans l'historique, uniquement les parties entre les joueurs en sélectionnant le bouton : "JOUEUR VS JOUEUR" ; ou uniquement les parties entre un joueur et un robot en sélectionnant le bouton : "JOUEUR VS ROBOT".

Aucun des trois derniers boutons ne peut être sélectionné en même temps qu'un autre de ceux-ci, et au moins un est toujours sélectionné.

## Page : Quitter

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/quitter_sketch.jpg)

Ici l'utilisateur a le choix entre deux boutons : "OUI" et "NON" ; qui lui permettent de répondre à la question affichée.
Si l'utilisateur appuie sur le bouton : "NON" ; il est dirigé vers la page d'**accueil**.
## Page : Règle

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/regle_sketch.jpg)

De cette page l'utilisateur peut revenir au menu avec le bouton : "MENU" ; ainsi que consulter la règle (qui est affichée dans le rectangle barré).
Les boutons en dessous du bouton "MENU" serviront à simplifier la navigation de l'utilisateur à travers l'interface, en déplaçant le texte en fonction du bouton sélectionné.

## Page : Paramètre

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/parametre_sketch.jpg)

A partir de cette page l'utilisateur peut revenir au menu avec le bouton "MENU", ainsi que consulter et modifier  les paramètres
les boutons en dessous du bouton "MENU" serviront à simplifier la navigation de l'utilisateur à travers l'interface, en déplaçant le texte en fonction du bouton sélectionné dans les paramètre, l'utilisateur pourra changer les options suivantes : 
* le volume : 
	* le volume général du jeu
	* la musique
	* le son des coups joués

* le thème : 
	* sombre ou clair

* jeu : 
	* affichage ou non de l'heure
	* suppression d'une partie de l'historique

* joueur : 
	* suppression d'un joueur
    
## Page : Crédit

![image](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/raw/branch/master/analyse/sketch/credit_sketch.jpg)

ici l'utilisateur peut retourner au menu avec le bouton "MENU", ainsi que consulter les personnes qui ont développé le jeu et lire une note que chaque a ajouté.