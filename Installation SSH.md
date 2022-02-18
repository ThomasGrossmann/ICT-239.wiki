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
Installer le package Sudo
* ``apt-get install sudo``

Donner les droits sudo à l'utilisateur ApacheAdmin
* ``usermod -aG sudo ApacheAdmin``

Faire en sorte que le mot de passe ne soit pas demandé lors d'une commande sudo
* Ouvrir le fichier /etc/sudoers
  * ``visudo``
* Ajouter la ligne suivante
  * ``ApacheAdmin   ALL=(ALL) NOPASSWD:ALL``
* ``CTRL + X`` pour fermer le ficher
* ``O`` pour sauvegarder avant de fermer
* ``ENTER`` pour revenir à la ligne de commande

#### Administration de SSH



#### Administration de Debian
