# Configuration : 
Pour ajouter un compte mail : 
* Se connecter en ssh sur le server Mail
* Entrer dans le container mail (ici le nom du container est "mail")

   `docker exec -it mail /bin/bash`
* Obtenir le hash d'un nouveau mot de passe : 
   
   `doveadm pw -s CRYPT`
   
   (Entrer le mot de passe voulu et copier la réponse en incluant {CRYPT})
* Modifier le fichier `/etc/dovecot/dovecot-user`

   `<nouvelle-adresse-email>@wt1.ephec-ti.be:<hash-récupéré-à-l'action-précédente>`
* Sauver le fichier 
* Relaod le service Dovecot 

   `service dovecot reload`

