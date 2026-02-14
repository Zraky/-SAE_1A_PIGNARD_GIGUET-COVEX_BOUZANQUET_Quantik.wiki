# Diagramme de Cas D'utilisation

@startuml

actor Joueur

rectangle "Jouer une partie"{
	Joueur --- (Jouer la partie)
	(Se connecter / S'inscrire)<.."<<inclut>>"(Jouer la partie)
}

rectangle Historique{
	Joueur --- (Consulter une partie)
	Joueur --- (Rechercher un joueur)
	Joueur --- (Consulter le classement des joueurs)
	(Rechercher un joueur)"<<étend>>"..>(Consulter une partie)
	(Rechercher un joueur)"<<étend>>"..>(Consulter le classement des joueurs)
}

rectangle Paramètre{
	Joueur ------ (Modifier les paramètres du jeu)
	Joueur ------ (Modifier les informations d'un joueur)
}

rectangle Règle{
	Joueur ------ (Accéder aux différentes parties de la règle)
}

rectangle Crédit{
	Joueur --- (Consulter les crédits)
}

@enduml

# Tableau

[Tableau.ods](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/src/commit/903b9a455bc55caab750f6d5507549f11ac6b6df/analyse/casDUtilisation/Cas%20d%27utilisation.ods)

[Tableau.xlsx](https://codefirst.iut.uca.fr/git/2025_SAE_1A/SAE_1A_G2_PIGNARD_GIGUET-COVEX_BOUZANQUET_Quantik/src/commit/903b9a455bc55caab750f6d5507549f11ac6b6df/analyse/casDUtilisation/Cas%20d%27utilisation.xlsx)

    
 