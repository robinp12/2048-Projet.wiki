Premièrement, la logique du jeu ne fut pas évidente à mettre au point en programmant étant donné tous les cas à traiter pour chaque déplacement. 
Par exemple, lors de chaque déplacement, nous devions définir si le chiffre en question devait soit se déplacer , se multiplier ou rester à sa position initiale. Le tableau à double entrée nous a bien aider dans ce cas-ci pour vérifier les conditions suivantes :
-	La valeur en mouvement va-t-elle rencontrer d’autres valeurs ? Si non, elle s’arrête à la fin de sa colonne.
Si oui :
-	Une valeur identique est-elle présente à celle en mouvement dans la colonne en question.(elle se multiplie dans ce cas)
-	La valeur en mouvement est-elle bloquée par une valeur différente de la sienne.(Elle se bloque avant celle-ci

Nous avons pris énormément de temps à comprendre comment fonctionnaient le frame et ses composants, l'affichage buguait et affichait le dernier élément en plein écran automatiquement. Après avoir résolu ce problème grâce au .setLayout(null) qui fait que l'on peut placer les éléments bruts grâce aux pixels sans que la position soit générée automatiquement, tout a commencé à être plus facile et nous avons su avancer comme nous le voulions. Nous avons voulu ajouter les boutons "flèches" sur la fenêtre pour pouvoir cliquer dessus au lieu d'utiliser le clavier physique, on peut donc jouer avec le clavier aussi bien qu'avec les boutons. On a d'abord essayé de trouver une formule pour générer les tuiles en fonction de la valeur entrée par l'utilisateur (ex: 4x4) mais trop compliquée, on a décidé d'utiliser un switch-case pour chacune des valeurs. Le score, le temps et la couleur du titre qui change au lancement sont synchronisés sur le timer.

Finalement, on a également essayé de créer une communication locale avec les sockets pour pouvoir jouer le jeu en 1vs1 sur deux écrans. Malheureusement, nous n’avons toujours pas réussi à mettre cela au point. 
