# Situation 1
## Rapport de Dépannage - Problème de Démarrage du Serveur Apache
## Outils / commandes
### netstat
- Machine/Lien : Serveur Apache
- Commande : `netstat -nltpu`
- Cette commande ci est utilisée afin d'obtenir des infos sur les ports d'écoute ainsi que les ports et adresses sur lesquels il y à des connexions TCP et UDP. Il donne également les adresses Ip des appareils avec lesquels il est en relation. Dans ce cas-ci je l'utilise afin de connaitre sur quel(s) port(s) le serveur Apache écoute ainsi que les adresses Ip.

### links
- Machine/Lien : Client
- Commande : `links http://www.formation.lab`
- Cette commande ci lance un navigateur web en mode texte basique affichant la page web demandée via l'URL si le résolveur DNS réussi la conversion d'adresse Ip en URL et vice-versa. Il affiche un ou des messages d'erreurs correspondant à la source du problème si il y en a une. Dans le cas présent je l'utilise afin de voir ce que le serveur Apache réponds étant donné que le résolveur DNS fonctionne et traduit bien les adresses.

### ls et cat
- Machine/Lien : Serveur Apache
- Commande : `ls /etc/apache2/mods-enabled/` et `cat /etc/apache2/apache2.conf`
- Ces deux commande permettent d'afficher ce qui se trouve dans un répertoire pour la commande ls et afficher le contenu d'un fichier pour la commande cat.

### a2ensite
- Machine/Lien : Serveur Apache
- Commande : `a2ensite 000-default.conf` et `a2ensite default-ssl.conf`
- Cette commande permet d'activer les configurations des virtualhost en créant des liens symboliques dans le répertoire `sites-enabled`.

### a2enmod
- Machine/Lien : Serveur Apache
- Commande : `a2enmod mpm_prefork` et `a2enmod authz_core` et `a2enmod dir`
- Cette commande permet d'activer des modules de Apache en créant des liens symboliques dans le répertoire `mods-enabled`.

### mkdir
- Machine/Lien : Serveur Apache
- Commande : `mkdir sites-enabled`
- Cette commande permet de créer un répertoire.

## Collecte des symptômes
* Pour commencer le serveur Apache ne voulait même pas démarrer, j'ai alors découvert après avoir reçu l'erreur ci dessous que plusieurs modules nécessaire au fonctionnement du serveur Apache n'étaient pas activés :

![Erreur lors du démarrage du serveur Apache, le module mpm_prefork n'est pas activé](https://github.com/Makker5000/Network-Admin/assets/115705028/b3b3ae6e-8bf0-4f80-b0e8-36b424c00b97)


* Après avoir solutionner le problème au dessus et avoir su démarrer le serveur Apache avec la commande `apache2ctl start`, lorsque je faisait une requête auprès du serveur via le client j'obtenais le message suivant :
 
![Capture d’écran de 2023-12-31 02-56-01](https://github.com/Makker5000/Network-Admin/assets/115705028/730a469a-0563-4f88-98f6-2cc7543c57c6)


* J'ai dés lors fait une analyse Wireshark également et j'ai remarqué que dans l'échange TCP le serveur faisait une demande de reset au client et l'échange se terminait là : 

![Capture d’écran de 2023-12-31 02-53-12](https://github.com/Makker5000/Network-Admin/assets/115705028/249ef7ce-b2a3-4654-94e3-5a34c6e8cc5f)
> La demande de reset dans ce cas-ci est dû au refus à cause du port concerné fermé.


* J'ai donc fait une vérification du port qui était à l'écoute avec la commande `netstat -nltpu` et j'ai vu ceci : 

![Capture d’écran de 2023-12-31 02-56-01 - Copie](https://github.com/Makker5000/Network-Admin/assets/115705028/9a4df7b9-e1e5-466b-b856-83320adc2884)
 

## Analyse et explication du problème
* Le serveur Apache ne voulait pas démarrer car il lui manquait les modules nécessaires au bon fonctionnement du serveur qui sont : le module `mpm_prefork` qui est le Module de Multi-Processus qui va gérer les requêtes et à quel processus enfant il va l'envoyer. Le module `authz_core` qui sert à autoriser ou refuser l'accès à certaines zones du site web, et le module `dir` qui permet la redirection des adresses se terminant ou non par un répertoire avec ou sans slash.
* Le port d'écoute n'était pas le port par défaut 80 qui est le port d'écoute de base utilisé par http (donc non sécurisé), ce qui avait pour effet que la requête était refusée.
* Ensuite il fallait également activer les fichiers de configuration du virtualhost afin qu'il fournisse la bonne page html. 

## Proposition de résolution
1. J'ai donc résolu ce premier problème en créant le répertoire nécessaire aux modules activés qui est `mods-enabled` dans le chemin `/etc/apache2`
```mkdir mods-enabled```
Et puis j'ai activés les 3 modules nécessaires 
```
a2enmod mpm_prefork
a2enmod authz_core
a2enmod dir
```

2. J'ai résolu le deuxième problème en changeant le port d'écoute dans le fichier de configuration d'apache en modifiant la commande `Listen 8080` en `Listen 80` et j'ai redémarré le serveur. Le port d'écoute 80 étant le port d'écoute par défaut d'http.

3. J'ai ensuite terminé en créant le répertoire manquant `sites-enabled` et en activant les configurations des virtualhost contenu dans `sites-available`
```
mkdir sites-enabled
a2ensite 000-default.conf
a2ensite default-ssl.conf
```

4. Pour prévenir de futures erreur j'ai également créer le répertoire de log correspondant au virtualhost dans le chemin `/var/log/apache2` afin de faciliter le troubleshooting.
```
mkdir www
```

## Résultat attendus
![Capture d’écran de 2023-12-31 04-09-58](https://github.com/Makker5000/Network-Admin/assets/115705028/2a35b025-802b-488d-b56b-b8f3c0bdf257)

## Conclusion
Le problème du serveur Apache non démarré a été résolu en activant les modules nécessaires, en modifiant le port d'écoute d'http et en activant les sites par défaut (en plus de vérifier la présence du fichier de log d'erreurs du virtualhost).

# Situation 2
## Rapport de Dépannage - Problème d'accès a la page Web
## Outils / commandes
Les commandes utilisées sont [`links`](https://github.com/Makker5000/Network-Admin/wiki/Troubleshooting-Web#links), [`a2enmod`](https://github.com/Makker5000/Network-Admin/wiki/Troubleshooting-Web#a2enmod), [`ls` et `cat`](https://github.com/Makker5000/Network-Admin/wiki/Troubleshooting-Web#ls-et-cat) ainsi que [`mkdir`](https://github.com/Makker5000/Network-Admin/wiki/Troubleshooting-Web#mkdir). (Vous pouvez retrouver les descriptions en cliquant sur chacun des termes.)

## Collecte des symptômes

## Analyse et explication du problème

## Proposition de résolution

## Résultat attendus

## Conclusion

