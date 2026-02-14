## Description de l'architecture


Notre projet Quartli est un projet réalisé en .net, il est actuellement hébergé sur le git de CodeFirst. Comme nous pouvons le voir dans l'architecture de l'application ci-dessus le projet a plusieurs spécificité :


Des classes et les méthodes sont écrite en C# pour le back-end, elles sont liées aux tests qui permettent de vérifier leur bon fonctionnement, et elle sont aussi lié à la console ce qui permet des vérification manuel du code.
Pour le front-end nous avons utilisé du MAUI en XAML, qui stock actuellement les différentes vues de notre jeu.
Pour finir nous avons un drone ainsi qu'un sonar qui nous permettent d'avoir une analyse détaillée de notre projet et nous faisant part de différentes informations qui nous permettent de l'améliorer.


#### **-- 1 Description des différente partie qui compose notre projet :**

- Quantik
C'est dans ce dossier que toutes les vues sont stocké

- Quantik Console
C'est là que toute les informations nessecaire pour l'execution du programme uniquement en console sont stocké

- Quantik Model
C'est ici que tout ce qui est néssesaire a l'execution du programme est stocké

- QuantikUnitTest
Ici sont stocké tous les test qui vérifie le bon fonctionnement du programme.

- Analyse
Ce dossier nous permet de stocké toutes les information liée à l'utilisation de notre programme.

#### **-- 2 Description des classe :**

- ConvertisseurCoordonneeTableau
Cette classe sert à gérer la conversion entre les coordonnées d'un tableau et des coordonnée x et y.

- Coordonnee
variable regroupant x et y.

- Gestionnaire de joueurs
Contient les joueurs dans une partie, le joueur 1, le joueur 2 et le joueur courant.

- Programme
contient la boucle de jeu et ce qui en découle.

- JoueurEnPartie
Classe abstraite qui représente un joueur dans la partie
    Humain : Joueur humain.
    Robot : Bot, joue aléatoirement en respectant les règles.

- ConditionPosePiece
Contient toutes les différentes conditions pour poser une pièce sur le plateau de jeu.

- Plateau
Grille de jeu.

- Piece
A une forme et une couleur, est destinée à aller sur le plateau suite au choix d'un joueur

- VictoireVerification
vérifie les différentes manières de gagner.

- Partie
créer une partie, qui répertorie le nombre de coup jouer dans celle-ci.
