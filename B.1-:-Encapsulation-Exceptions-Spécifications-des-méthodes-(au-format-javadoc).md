# Encapsulation
L’encapsulation est une règle consistant à cacher les données internes d’un objet en ne permettant l’accès à ces données qu’à travers des appels de méthodes. <br>

Cela permet de garantir l'intégrité de la classe.<br>

On accède/modifier une variable d'instance via des accesseurs.<br>

Voici des exemples d'exceptions dans l'application:<br>
![encapsulation1](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/encapsulation1.png)
![encapsulation2](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/encapsulation2.png)
# Exceptions
Une exception est une erreur se produisant dans un programme qui conduit le plus souvent à l'arrêt de celui-ci. <br>
Pour gérer au mieux,cibller les exceptions on peut utiliser le bloc try{..}catch{...} ou déclarer à la JVM que la méthode est à risque via le mot clé "throws".<br>
Voici des exemples d'exceptions dans l'application:<br>
![exception1](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/exception1.png)
![exception2](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/exception2.png)
# Spécifications des méthodes (au format javadoc)
Une spécification est un contrat entre le programmeur d'une classe et l'utilisateur de celle-ci. 
L'utilisateur s'engage donc à utiliser la méthode en respectant le contrat.<br>

On utilise le format javadoc dont voici quelques tags : <br>
-    @param ==> pour défnir les paramètres
-    @return ==> pour défnir le retour d'une méthode
-    @throws ==> pour défnir les exceptions propagées
-    @author ==> pour défnir l'auteur de la classe
-    @version ==> pour défnir la version de la classe
-    @see ==> pour défnir les référence à une autre méthode,classe,..
<br>

De plus il faut respecter certaines règles : <br>

-    Phrases courtes
-    Utiliser la 3eme personne
-    Si besoin détailler le fonctionnement de la méthode
-    Les tags @param et @return doivent être systématiquement indiqués (sauf méthodes sans paramètres ou méthodes void)
-    On peut structurer les phrases via des balises HTML: 
-        '<b>','<p>','<i>','<ul>'

<br>
 Voici des exemples d'exceptions dans l'application:<br>

![spécification1](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/sp%C3%A9cification1.png)
![spécification2](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/sp%C3%A9cification2.png)