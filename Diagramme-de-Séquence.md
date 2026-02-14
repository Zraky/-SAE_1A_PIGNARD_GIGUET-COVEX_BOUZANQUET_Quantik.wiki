## Diagramme de Séquence

    Pour commencer le joueur saisi son pseudo, ensuite des vérifications sont faites pour savoir si ce pseudo existe déjà, si oui une confirmation de son lui sera proposé, si c'est bien lui ou non.

    Ce même joueur choisi ensuite sa couleur de jeu qui est également suivi d'une vérification, si la couleur existe.

    Le joueur choisi s'il veut jouer contre un autre joueur ou contre un robot.
        S'il joue contre un joueur, un choix de pseudo sera proposé, suivi des mêmes vérification que pour le Joueur 1 et d'une vérification que 	les 2 pseudo ne sont pas identiques.

        Si c'est un robot, alors un robot sera créé.

    Choisir une couleur sera proposé si le Joueur 2 est un humain et non un robot, cette opération sera suivi d'une vérification que la couleur existe puis qu'elle n'est pas la même que le Joueur 1.

    La partie peut alors se créer et la boucle de jeu démarre : 

    Tant qu'il n'y a pas de victoire, celle-ci continu.
        Le JoueurCourant Sélectionne une pièce, une vérification pour voir si le nombre de pièce restant lui permet de sélectionner celle voulu 	est faite.
            Si l'emplacement choisi par le joueur pour poser sa pièce est disponible, alors le plateau la reçoit.
            Puis des vérifications de victoires sont effectuées, pour voir si le coup joué à clôturer la partie.
        Le tour change, et le JoueurCourant devient l'autre joueur.

    Si les vérifications de victoires sont concluantes, la partie est terminée, suite à quoi le joueur peut choisir de Quitter, joueur une Revanche, ou une Nouvelle Partie.