## Démarrer les containers d'Apache Spark

Pour démarrer Spark ,je dois être  dans le même répertoire que **docker-compose.yml**, et je vais lancer lancer le docker-compose pour pui dire, prends ce qu'il y a dans le yml et crée moi les containers qui sont indiqués avec la commande suivante : 
    
    sudo docker-compose up

![](https://github.com/hebabaze/pic/blob/master/docker-compose%20up.PNG)

Dans le reste de log ,On voit que le serveur a démarré ici et que le worker ensuite a démarré. Il s'est connecté au master.  les deux dernières informations qui sont les plus importantes. Le master qui annonce, j'ai enregistré un worker avec deux cœurs et un Giga de RAM. Et le worker dit, moi, j'ai été enregistré par le master.

![](https://github.com/hebabaze/pic/blob/master/docker-compose%20up%20R%C3%A9sult%20.%20PNG.PNG)

* si il vous affiche un message d'erreur que le docker service est masqué ,veuillez exécuter la commande suivate :
    
   `sudo systemctl unmask docker.service`

 Donc, ensuite, on démarrer notre environnement. je vais ouvrir une nouvelle session, de façon à pouvoir conserver mes containers de cœurs démarrés et puis travailler sur une autre session(termminal). 









