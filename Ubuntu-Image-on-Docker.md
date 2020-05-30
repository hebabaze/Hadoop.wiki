* **Télécharger l'image d'ubuntu:**

si l’image n'existe pas cette commande permet de télécharger automatiquement l'image ubuntu et accéder au 

   `sudo docker run -it ubuntu bash`

    ![](https://github.com/hebabaze/pic/blob/master/docker0.PNG)

* **Pour afficher les images docker**

   `sudo docker image ls`

    ![](    https://github.com/hebabaze/pic/blob/master/docker1.PNG)
* **Pour changer le nom de l'image docker : 
   
   `sudo docker rename  magical_galileo ubuntux`

* **Pour afficher les container actif** 

   `sudo docker ps`

  ![](https://github.com/hebabaze/pic/blob/master/docker2.PNG)
|| Option -a, --all ,Show all containers (default shows just running)||

* **Accéder au container** 

   `sudo docker run -it ubuntu bash`

    || l'option -it permet d'allouer un terminal tty interactif||

* **Networking  :**
 1. installer les outils réseaux de base (dans le cas ou ils sont absent)

   `apt-get install net-tools`
  
 2. affichage de table de routage : 
   
    `route `
   la passerelle est l'interface créer par le docker dans la machine hote " docker0" par exemple 

* **Arrêter notre container**
  1. depuis notre container taper la commande : exit
  2. depuis la machine hote taper la commande : sudo docker stop <docker_id>