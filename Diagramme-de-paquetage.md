## Diagramme de paquetage

## Description du diagramme de paquetage

Le paquetage **[Console]** contient le fichier *Programme.cs* qui est le point d'entrée de l'application console.
> - Programme.cs

Le paquetage **[Application]** joue le rôle central du projet, il lie la console, la vue et le modèle.

Le paquetage **[Vues]** contient les fichiers .xaml des différentes vues présentes pour notre projet ainsi que leur fichier .cs correspondant nécessaire pour le databinding.
> - Acceuil.xaml (Acceuil.cs)
> - DebutPartie.xaml (DebutPartie.cs)
> - FinPartie.xaml (FinPartie.cs) 
> - Historique.xaml (Historique.cs)
> - Jeu.xaml (Jeu.cs)
> - Parametre.xaml (Parametre.cs)
> - PausePartie.xaml (PausePartie.cs)
> - Regle.xaml (Regle.cs)
> - App.xaml (App.cs)
> - Credit.xaml (Credit.cs)
> - MasquerLaBarreDeNavigation.cs


Le paquetage **[Modèle]** contient, divisé en deux parties : les évènements dans une première et les fichiers servant à coder la logique du jeu et de l'application.

a. Events
> - ChoixCouleurDifferente.cs
> - ChoixPieceInvalide.cs
> - ChoixPseudoInvalide.cs
> - DessinerPlateau.cs
> - ErreurPosePiece.cs
> - FinDeLaPartie.cs
> - InventaireVide.cs
> - MauvaisChoixCouleur.cs
> - ObtenirCoordonneePiece.cs
> - PremierJoueurAJouerInvalide.cs
> - ReponseInvalide.cs

b. Autres fichiers du modèle
> - Chargeur.cs
> - ChargeurStub.cs
> - ConvertisseurCoordonneeTableau.cs
> - Coordonnee.cs
> - Date.cs
> - GestionnaireDeJoueurs.cs
> - Humain.cs
> - InformationDesJoueursQuiVeulentJouer.cs
> - IChargeur.cs
> - Joueur.cs
> - JoueurEnPartie.cs
> - Partie.cs
> - PartieJouee.cs
> - Piece.cs
> - PieceJouee.cs
> - Plateau.cs
> - PoserPieceVerification.cs
> - Robot.cs
> - VictoireVerification.cs
> 

Enfin, le paquetage **[TestsUnitaires]** contient tout les tests unitaires utiles pour notre projet.
> - ConvertisseurTests.cs
> - CoordonneeTests.cs
> - GestionnaireDeJoueursTests.cs
> - IChargeurTests.cs
> - JoueurEnPartieTests.cs
> - JoueurTests.cs
> - PartieTests.cs
> - PieceTests.cs
> - PlateauTests.cs
> - PoserPieceVerificationTests.cs
> - VictoireVerificationTests.cs

Le paquetage **[Persistance]** contient les fichiers nécessaires à la sauvegarde et au chargement des parties, ainsi qu'à l'enregistrement des parties jouées, qu'elles soient terminées ou non. Cela permet de consulter les parties terminées via l'historique ou de reprendre une partie en cours. Ce paquetage gère également la sauvegarde et le chargement des joueurs, ainsi que la liste des pseudonymes interdits.
> - Chargeur.cs
> - ChargeurStub.cs
> - DataManager.cs
> - Enregistreur.cs
> - IChargeur.cs