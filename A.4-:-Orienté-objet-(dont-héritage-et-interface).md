 #  Concepts orienté-objet
La programmation orientée objet permet de représenter toutes les problématiques imaginables, un objet peut donc être représenté comme par Classe avec des caractéristiques ( attributs ) et des fonctionnalités ( méthodes ). De cette manières avec une classe on peut instanciés une infinité d'objets définis par cette Classe.

## L'héritage
l'héritage c'est le fait de spécialiser une classe, lui ajouter des caractéristiques/méthodes.
-     Par exemple une classe rectangle ( Classe enfant ) hérite d'une classe carré ( Classe parent ).
Au niveau du code l'héritage est représenté par le mot "extends".<br>
Voici des exemples d'héritages dans l'application:
-   Les deux Classes de la vue( MainView et ParamView ) héritent de la classe JFrame
-   La Classe "Model" hérite de la Classe DefaultTableModel
<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/hertitage1.png)<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/hertitage2.png)<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/hertitage3.png)

## Le polymorphisme
c'est le fait qu'une variable ou une méthode peuvent prendre plusieurs forme .
On surcharge une méthode via l'utilisation du mot "@overload" ou peut peut ré-écrire une methode via l'utilisation du mot "@override"
-    ex : somme(int, int) vs somme(int, float) vs somme(int, int, int)
Voici des exemples d'héritages dans l'application:
-   Dans la Classe MainView avec la méthode "add()";
-   Dans la Classe MouseClicked avec l'utilisation du mot "@override"
![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/polymorphisme1.png)

## L'abstraction
Une classe abstraite est quasiment identique à une classe normale sauf qu'elle ne peut pas être instanciée. Il s'agit d'une superclasse.
Elle est définie par l'ajout du mot "abstract".
Voici des exemples de classes abstraites dans l'application:
-   La Classe abstraite "DbCon" 
-   La Classe abstraite "DbAction" qui hérite de la classe abstraite DbCon 
Ces 2 classes abstraite ne peuvent pas être instanciés, elles contient des méthodes que vont hériter d'autres classes tel que BoutonAddClicked, BoutonUpdateClicked,...
<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/abstraction1.png)<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/abstraction2.png)

## Les interfaces
Une interface peut être vu comme un nouveau supertype, une super Classe abstraite, composée uniquement de méthodes avec le corps vide.
L'interface doit être définie par le mot "interface" à la place de "class" et elle est implémentée" dans une autre Classe via le mot "implements".
Voici des exemples d'utilisation d'interface dans l'application:
-   BoutonAddClicked
-   BoutonUpdateClicked
-   BoutonUpdateClicked
<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/interface1.png)<br>

![](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/interface2.png)