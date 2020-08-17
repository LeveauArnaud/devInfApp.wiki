# Tests unitaires
Un test unitaire est un procédé permettant de s'assurer du bon fonctionnement d'une unité de programme : <br>
-   une fonction
-   une classe
-   ...
<br>
Il existe 2 types de test unitaire : <br> 

-    les tests boite noire (black-box) et les tests boîte blanche (white-box). Les tests boîte noire se font sans que le testeur ne connaisse le contenu de la méthode qu'il va tester 
-    les tests boite blanche donne accès au contenu de la méthode à tester
<br>
Les deux ont leurs avantages et inconvénients : lorsque l'on teste en boite noire, on teste réellement ce que devrait faire la méthode. Les tests pourront être plus précis mais on risque alors d'oublier le but final de la méthode. 

<br>

Pour effectuer ces tests unitaires , le framework JUnit est là.
<br>

***

Dans le repo git sous le package test se trouvent les classes tests de l'application.<br>
Par exemple, le test "TestCrud" qui teste les action crud de l'application dans l'ordre suivant get(),add(),update(),delete().
