### VueGUI2048.java
J'ai pris énormément de temps à comprendre comment fonctionnaient le frame et ses composants, l'affichage buguait et affichait le dernier élément en plein écran automatiquement.
Après avoir résolu ce problème grâce au .setLayout(null) qui fait que l'on peut placer les éléments bruts grâce aux pixels sans que la position soit générée automatiquement, tout a commencé à être plus facile et j'ai su avancer comme je le voulais.
J'ai voulu ajouter les boutons "flèches" sur la fenêtre pour pouvoir cliquer dessus au lieu d'utiliser le clavier physique, on peut donc jouer avec le clavier aussi bien qu'avec les boutons.
On a d'abord essayé de trouver une formule pour générer les tuiles en fonction de la valeur entrée par l'utilisateur (ex: 4x4) mais trop compliquée, on a décidé d'utiliser un switch-case pour chacune des valeurs.
Le score, le temps et la couleur du titre qui change au lancement sont synchronisés sur le timer.

- Robin