
## Mission 1 : Web & DNS
### DNS
#### Fichiers et installations
* [Configuration DNS](https://github.com/ATHOOS/WoodyToys-2TL1-GRP1/tree/master/dns)
* Se placer dans le dossier dans lequel se situe le docker-compose.yml et taper la commande
`docker-compose up --build -d`
#### Difficultés rencontrées
Une grosse difficulté fut de comprendre le fonctionnement de Bind9 correctement et de réussir à l'implémenter dans notre serveur OVH.
### Web
#### Fichiers et installations
* [Configuration Web](https://github.com/ATHOOS/WoodyToys-2TL1-GRP1/tree/master/web)
* Se placer dans le dossier dans lequel se situe le docker-compose.yml et taper la commande
`docker-compose up --build -d`

***
****Attention**** il est à noter que nous n'avons qu'un seul docker-compose qui s'occupe de créer directement le serveur Web, le serveur DNS, et la base de données