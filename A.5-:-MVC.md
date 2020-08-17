# MVC
![MVC model](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/mvc.png)

MVC est un pattern architectural, c'est à dire qu'il dicte la structure global du logiciel.<br>
Cette structure peut être décomposée en 3 parties : modèle, vue, contrôleur.

## Le modèle
Il s'agit du coeur du programme,c'est ici que se trouvent les données, la logique de l'application.

## La vue
Il s'agit d'une "IHM" ( Interface Homme Machine ), c'est ce que l'utilisateur a sous les yeux pour interagir avec la machine.<br>
Une même application peut donc avoir plusieurs vues : 
- interface graphique ( SWT, AWT, swing, ... )
- un terminale ou une console
- une page web
- etc...
<br>
La vue transmet les actions utilisateurs au contrôleur qui va communiquer avec le modèle.

## Le contrôleur
Il permet de faire le lien entre le modèle et la vue lorsque d'une action d'un utilisateur sur la vue.<br>
De plus il aura pour rôle de contrôler les données avant de les transmettre au modèle via le parttern Strategy.