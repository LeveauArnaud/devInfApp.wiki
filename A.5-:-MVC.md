# MVC
![MVC model](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/mvc.png)

MVC est un pattern architectural, c'est à dire qu'il dicte la structure global du logiciel.<br>
Cette structure peut être décomposée en 3 parties : modèle, vue, contrôleur.

## Le modèle
Il s'agit du coeur du programme,c'est ici que se trouvent les données, la logique de l'application.
<br>
Dans l'application toute les classes du modèles se trouvent sous le package model.<br>
On y retrouve par exemple : <br>
* la classe Scout
* les classes DbCon et DbAction
* la classe AppConstants

## La vue
Il s'agit d'une "IHM" ( Interface Homme Machine ), c'est ce que l'utilisateur a sous les yeux pour interagir avec la machine.<br>
Une même application peut donc avoir plusieurs vues : 
- interface graphique ( SWT, AWT, swing, ... )
- un terminale ou une console
- une page web
- etc...
<br>
La vue transmet les actions utilisateurs au contrôleur qui va communiquer avec le modèle.<br>
Dans l'application toute les classes de la vue se trouvent sous le package vue.<br>
On y retrouve par exemple : <br>
* la classe MainView
* la classe ParamView

## Le contrôleur
Il permet de faire le lien entre le modèle et la vue lorsque d'une action d'un utilisateur sur la vue.<br>
De plus il aura pour rôle de contrôler les données avant de les transmettre au modèle via le pattern Strategy.<br>
Dans l'application toute les classes du contrôleur se trouvent sous le package controler.<br>
On y retrouve par exemple : <br>
* la classe ButtonAddCkicked
* la classe ButtonDeleteCkicked
* ...

## Fonctionnement dans l'application
Par exemple dans la classe MainView se trouvent des Listener, lors d'un évènement sur ce Listener, le contrôleur adéquat est appelé et il s'occupe de faire le lien entre le model est la vue.