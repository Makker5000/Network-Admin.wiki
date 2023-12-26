# Situation 1
## Rapport de Dépannage - Problème de Démarrage du Serveur Apache
### Outils / commandes
¤ netstat
Machine/Lien : Serveur Apache
Commande : netstat -nltpu
- Cette commande ci est utilisée afin d'obtenir des infos sur les ports d'écoute ainsi que les ports et adresses sur lesquels il y à des connexions TCP et UDP. Il donne également les adresses Ip des appareils avec lesquels il est en relation. Dans ce cas-ci je l'utilise afin de connaitre sur quel(s) port(s) le serveur Apache écoute ainsi que les adresses Ip.

¤ links
Machine/Lien : Client
Commande : links http://www.formation.lab
- Cette commande ci lance un navigateur web en mode texte basique affichant la page web demandée via l'URL si le résolveur DNS réussi la conversion d'adresse Ip en URL et vice-versa. Il affiche un ou des messages d'erreurs correspondant à la source du problème si il y en a une. Dans le cas présent je l'utilise afin de voir ce que le serveur Apache réponds étant donné que le résolveur DNS fonctionne et traduit bien les adresses.


## Collecte des symptômes

Dédution : Le serveur Apache écoute sur le port 8080 au lieu du port 80.
Output : 
Dédution : Le client ne peut pas se connecter au serveur Apache.
Output : "Error loading http://www.formation.lab/ Connection refused"

Outil : ls et cat
Machine/Lien : Serveur Apache
Commande : ls /etc/apache2/mods-enabled/ et cat /etc/apache2/apache2.conf
Output : Les modules 'mpm_prefork', 'authz_core', et 'dir' ne sont pas activés, et le port d'écoute est défini comme 8080 dans le fichier 'apache2.conf'.
Outil : a2ensite
Machine/Lien : Serveur Apache
Commande : a2ensite 000-default.conf et a2ensite default-ssl.conf
Output : Activation des sites par défaut.
Description du problème
Emplacement de l'erreur
L'erreur se situe dans le non-démarrage du serveur Apache en raison de l'absence des modules nécessaires, du mauvais port d'écoute, et de l'activation des sites par défaut.
Lien entre les symptômes et l'erreur
Les modules requis ne sont pas activés, le port d'écoute est incorrect, et les sites par défaut ne sont pas activés, ce qui entraîne le refus de connexion.
Proposition de solution
Actions à entreprendre
Activer les modules 'mpm_prefork', 'authz_core', et 'dir'.
Modifier le port d'écoute d'Apache de 8080 à 80.
Activer les sites par défaut.
Validation de la résolution
Activation des modules :

Commande : a2enmod mpm_prefork, a2enmod authz_core, a2enmod dir
Output : "Module mpm_prefork/authz_core/dir already enabled"
Modification du port d'écoute :

Modifier le fichier 'apache2.conf' pour changer le port de 8080 à 80.
Commande : nano /etc/apache2/apache2.conf
Output : Port modifié de Listen 8080 à Listen 80
Activation des sites par défaut :

Commande : a2ensite 000-default.conf, a2ensite default-ssl.conf
Output : "Site 000-default.conf/default-ssl.conf already enabled"
Redémarrage du serveur Apache :

Commande : service apache2 restart
Output : "Apache2 restarted successfully"
Vérification de l'accès au site depuis le client :

Commande : links http://www.formation.lab
Output : Accès au site sans erreur.
Vérification du fichier de log d'erreurs :

Commande : ls /var/log/apache2/
Output : Le fichier 'error.log' est présent.
Conclusion
Le problème du serveur Apache non démarré a été résolu en activant les modules nécessaires, en modifiant le port d'écoute, en activant les sites par défaut, et en vérifiant la présence du fichier de log d'erreurs. L'accès au site web depuis le client a été rétabli avec succès.