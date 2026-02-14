## Diagramme de Classe

**Programme** : contient la boucle de jeu et ce qui en découle ;

**GestionnaireDeJoueur** : contient le premier Joueur1, le second Joueur, et le joueur courant, qui change à chaque tour ;

**JoueurEnPartie** : classe abstraite qui représente un joueur dans la partie ;

**Humain** : joueur humain ;

**Robot** : une partie du programme qui simule un joueur et qui joue aléatoirement en respectant les règles ;

**PoserPieceVerification** : contient toutes les conditions qui interdisent un joueur de poser une pièce sur le plateau de jeu ;

**Plateau** : le plateau du jeu, qui contient la grille dans laquelle les pièces sont posées ;

**ConvertisseurCoordoneeTableau** : convertit des coordonnées en deux dimensions en une position d'un élément dans un tableau de seize éléments, l'inverse est également possible ;

**Coordonnee** : représente une coordonnée en deux dimensions ;

**Piece** : a une forme et une couleur et est destinée à aller sur le plateau après que le joueur est choisi la pièce qu'il veut jouer et à quel endroit du plateau il veut la mettre ;

**PieceAAfficher** : possède les caractéristiques nécessaires à l'affichage de la pièce dans le mode de vue choisi ;

**VictoireVerification** : vérifie si les pièces d'un joueur sont dans une configuration qui lui permettent de gagner ;

**Partie** : crée une partie et répertorie le nombre de coup joué par les deux joueurs, sa durée et sa date ;

**Date** : est une date, composée d'un jour, d'un mois et d'une année, chaque membre en décimal ;

**Parametre** : permet au (ou aux) joueur (ou joueurs) de modifier certains paramètres du jeu ;

**GestionnaireDeDonnee** : gère l'ensemble des données du logiciel ;

**Joueur** : est un utilisateur du logiciel qui a déjà joué une partie ;

**PartieJouee** : conserve les données de parties terminées et de partie qui n'est éventuellement pas terminée ;

**IChargeur** : est une interface qui permet de créer des classes qui chargent des données conservées dans des fichiers au démarrage du logiciel ;

**Chargeur** : charge les données conservées dans des fichiers, qui sont les données des précédentes utilisations du logiciel au démarrage de celui-ci ;

**ChargeurStub** : charge des données identiques à chaque démarrage du logiciel lors de sa création pour effectuer les tests des fonctions ;

**Enregistreur** : enregistre les données du logiciel relatives aux joueurs dans des fichiers lors de la fermeture du logiciel ;

**Parametre** : permet de changer le thème de couleur du logiciel ;

**Historique** : affiche les informations des parties terminées, permet de supprimer un joueur et permet de supprimer une partie ;

**Regle** : contient le texte de la règle et les illustrations d'exemple de situation ;

**Credit** : contient les crédits à afficher.