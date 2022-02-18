### Installation SSH

#### Site miroir
Tout d’abord, il faut modifier le fichier avec les sites miroir afin de pouvoir installer openssh-server.

* ``nano /etc/apt/sources.list``
* Mettre en commentaire les deux lignes présentes
* Rajouter la ligne suivante :
   * ``deb http://debian.ethz.ch/debian stretch main contrib non-free``
* ``CTRL + X`` pour fermer le ficher
* ``O`` pour sauvegarder avant de fermer
* ``ENTER`` pour revenir à la ligne de commande

#### Openssh-server
* ``apt-get update && apt-get upgrade`` afin de mettre à jour les dépôts.
* ``apt-get install openssh-server``

#### Config SSH

##### Ajouter un utilisateur
* Se connecter en root
* ``apt-get install adduser``
* ``adduser --force-badname ApacheAdmin``

##### Sudo
* ``apt-get install sudo``
Donner les droits sudo à l'utilisateur ApacheAdmin
* usermod -aG sudo ApacheAdmin

#### Administration de SSH



#### Administration de Debian
