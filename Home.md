# Qu'est-ce qu'un Serveur web : 

Un serveur Web est un serveur informatique utilisé pour publier des sites web sur Internet ou un intranet. L'expression « serveur Web » désigne également le logiciel utilisé sur le serveur pour exécuter les requêtes HTTP, le protocole de communication employé sur le World Wide Web.
Un serveur web diffuse généralement des sites web, il peut contenir d'autres services liés comme l'envoi d'e-mails, du streaming, le transfert de fichiers par FTP, etc.

# Installation : 

### Première étape télécharger l'image : 

> docker pull  eboraas/apache-php:latest

### Lancer le container : 

> docker run -it -p 80:80 -p 443:443 --name=apache --dns=51.255.42.238 \

> --volume=/home/"$USER"/wt5-apache/www/:/var/www/ \

> --volume=/home/"$USER"/wt5-apache/etc/:/etc/apache2/ \

> --volume=/home/"$USER"/wt5-apache/log:/var/log/apache2/ \

> --volume=/home/"$USER"/wt5-apache/ssl:/etc/ssl/ \

> eboraas/apache-php


`--dns=  pour spécifier le dns avec lequel on travail.`

`port 80, pour la consultation d'un serveur HTTP par le biais d'un navigateur web`

`port 443, pour les connexions HTTP utilisant une surcouche de sécurité de type SSL : HTTPS`


_La notion d'hôtes Virtuels (Virtual Hosts) permets de gérer simultanément plusieurs arborescences Web._

**Ici se trouvent les différents VHosts dont nous avons besoin.**

![Vhost](http://i.imgur.com/w2Edjqd.png)

**Comment les configurer**

![CFGVHost](http://i.imgur.com/EARnXys.png)


**Restreindre l'accès d'un site**

![Restreindre accès](http://i.imgur.com/E0eju9d.png)


**Dans ces dossiers se trouvent les fichiers web correspondant à chaque site web.**

![Fichiers Web](http://i.imgur.com/8sCehEw.png)



### Maintenance : 

Arrêter le container : 

> docker stop apache

Fonctione avec le --name du container

Supprimer le container arrêté : 

> docker rm apache

Accèder au container en mode console : 

> docker exec -it apache bash 