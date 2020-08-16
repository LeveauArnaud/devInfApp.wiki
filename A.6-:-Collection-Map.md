# Collection/Map

Il s'agit de collections d'objets dynamiques, c'est à dire qu'elles n'ont pas de taille fixe.<br>

On y retrouve des objets List et des objet Maps.
## Les List ( LinkedList, ArrayList,.. ) 
Elle sont considérés comme des tableaux extensibles à volonté.
- LinkedList ou liste chainée est une liste ou chaque éléments est lié aux éléments qui l'entoure via des références sur ceux-ci.<br>
Cela est intéressant pour une petite liste car la liste peut vite devenir lourde avec les références! et si il faut ajouter des données en milieu de liste.
![LinkedList](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/linkedList.png)
- ArrayList est un tableau extensible mais en plus il accepte tout type de données.<br>
On peut facilement manipuler la liste et les données via les méthodes ( add(),get(),size(),... ).
De plus les ArrayList sont rapides même avec de gros volume ! mais moins intéressant lorsqu'il faut ajouter des données en milieu de liste.
![ArrayLIst](https://github.com/LeveauArnaud/devInfApp/blob/master/wikiImg/arrayList.png)

## Les Maps ( HashMap, TreeMap,... ) 
Il s"agit de collections qui utilisent le principe des couple clé-valeur.
Point négatif, plus il y aura de données dans un Maps plus il sera lent et lourd du au clé pour chaque valeur. 

## Dans l'application

L'application utilise des collections de types List et plus particulièrement ArrayList.<br>
L'ArrayList est utilisé pour stocker notre liste d'objet "Scout" récupéré sur la base de donnée.



