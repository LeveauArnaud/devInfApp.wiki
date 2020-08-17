# Interface utilisateur ergonomique
L'interface utilisateur est légère et facile d'utilisation.<br>
L'interface utilise les couleurs de l'unitée scoute ( jaune et noir ) ainsi que les 2 polices issues de la charte graphique des scouts.( [voir Cahier des charges ](https://github.com/LeveauArnaud/devInfApp/wiki/A.2-:-Cahier-des-charges))
## Fenêtre principale
![userInterface](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/userInterface.png)
Elle peut être décomposée en 3 parties : 
- En haut une barre Menu avec un onglet symbolisé par la petite clé pour ouvrir la fenêtre des paramètres.
- Sur la gauche on retrouve un tableau scrollable avec la liste des scouts.
- Sur la droite un formulaire pour la modification,suppression,ajout d'un nouveau scout. En dessous de celui 4 boutons symbolisés par des images représentant leurs actions.

Dans le tableau pour la colonne des cotisations, les cellules sont s'affichent en vert(1) ou rouge (0).

Lors d'un click sur une ligne du tableau 2 actions se produisent : 
- la ligne devient jaune 
- les informations du scouts, s'affichent en détail dans les différents champs du formulaire situé à droite du tableau.

Lors d'un click sur un bouton en dessous du formulaire : 
- Bouton add, les données du formulaire sont ajoutées dans la DB , l'utilisateur reçoit un message de confirmation via une petite fenêtre et les données du tableau sont rafraîchies.
- Bouton update, les données du formulaire sont modifiées dans la DB , l'utilisateur reçoit un message de confirmation via une petite fenêtre et les données du tableau sont rafraîchies.
- Bouton delete, les données du formulaire sont supprimées dans la DB , l'utilisateur reçoit un message de confirmation avec validation de l'action via une petite fenêtre et les données du tableau sont rafraîchies.
- Bouton clear, le formulaire est vidé de ses données.

## Fenêtre des paramètres
![userInterface](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/userInterfaceParam.png)
Elle est composée d'un formulaire contenant 3 champs avec les informations de la base de données.<br>
Celle-ci peuvent être modifiées et sauvegardées via le bouton connexion.