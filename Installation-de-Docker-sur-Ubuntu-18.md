
**requirement :**
>    
     sudo apt update
     sudo apt install curl

1.  J'ai récupéré ici avec « curl » une clé pour la signature des dépôts de Docker.
   
       `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add –`
 
* Pour vérifier ma signature : 

     `sudo apt-key fingerprint 0EBFCD88`

2. Ensuite, j'ai ajouté, à l'aide de add-apt-repository ces dépôts dans ma liste de dépôts sur Ubuntu.

   ` sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`

3. Ensuite j'ai fait un sudo-apt-get-update pour mettre à jour la liste de ces dépôts:

    `sudo apt-get update`
4. installation de service docker engine et containerd:
   
   `sudo apt-get install docker-ce docker-ce-cli containerd.io`

