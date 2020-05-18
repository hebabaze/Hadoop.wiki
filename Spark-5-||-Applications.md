## Calculer des occurrences de mots:
> Note ==> le RDD :tr est déjà créer dans le chapitre précédent et on est dans le shell de pyspark
* **faltmap **: pour mettre chaque mot dans un ligne
* **map **: pour faire retourner chaque mot avec un clé 

   **`tr.flatMap(lambda x:x.split()).map(lambda x:(x,1)).take(4)`**
* Pour ajouter un filtre ,n'affiche que les mots qui contient Gutenberg par exemple : 
  
   **`  tr.flatMap(lambda x:x.split()).map(lambda x:(x,1)).filter(lambda x: 'Gutenberg' in x ).take(4)`**

![]( https://github.com/hebabaze/pic/blob/master/app0.PNG)
* **reduceByKey** : transformation réduire , c'est une méthode d'un RDD spécifique qui est un RDD de paire clé/valeur
    
**`tr.flatMap(lambda x:x.split()).map(lambda x:(x,1)).filter(lambda x: 'Gutenberg' in x ).reduceByKey(lambda a,b:a+b)`**

![](https://github.com/hebabaze/pic/blob/master/app01.PNG)