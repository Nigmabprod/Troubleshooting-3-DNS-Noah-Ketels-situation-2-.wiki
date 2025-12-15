< Troubleshooting 3, Situation 2 >  
Auteur(s) : Noah Ketels  
Date : 15/12/2025  
Usage des IAGs : Utilisée uniquement pour m’aider à rédiger le rapport.

## 1. Bug Report
Dans le labo GNS3, j’ai démarré les machines (DHCP, résolveur DNS, SOA et serveur WWW), puis j’ai testé l’accès au site **www.woodytoys.lab** depuis le PC “atelier”.  

Au niveau réseau, le serveur web répondait bien au ping via son nom, donc la résolution DNS + la connectivité IP semblaient correctes.  

Par contre, dès que j’essayais d’ouvrir le site avec `links http://www.woodytoys.lab`, je tombais sur une page d’erreur “Not Found / 404” au lieu de la page d’accueil.

<img width="991" height="625" alt="Capture d’écran 2025-12-15 152659" src="https://github.com/user-attachments/assets/fd2663be-3ed1-422d-ac45-ee7a9a8c344d" />

## 2. Collecte des symptômes
- Outil : `ping` (depuis “atelier”)  
  - Paramètres : `ping www.woodytoys.lab`  
  - Output attendu : réponses ICMP si DNS + réseau OK  
  - Output obtenu : réponses et 0% de perte  
  - Déduction : DNS et connectivité vers le serveur WWW OK, donc le problème n’a pas l’air d’être “réseau pur”.

<img width="937" height="638" alt="Capture d’écran 2025-12-15 152745" src="https://github.com/user-attachments/assets/4a928052-fc52-4ddf-8b06-feda7144ab00" />

- Outil : `links` (depuis “atelier”)  
  - Paramètres : `links http://www.woodytoys.lab`  
  - Output attendu : affichage de la page d’accueil  
  - Output obtenu : message “Not Found / 404”  
  - Déduction : le service web répond, mais il n’arrive pas à servir la page demandée (souvent lié au document racine ou au fichier d’index).

- Outil : `ls` (sur le serveur WWW)  
  - Paramètres : aller dans `/var/www/html/www` et faire un `ls`  
  - Output attendu : présence d’un fichier du type `index.html`  
  - Output obtenu : `index.html` est bien présent  
  - Déduction : le fichier existe, donc si Apache ne l’affiche pas, c’est probablement qu’il cherche un autre nom de fichier par défaut.

## 3. Identification et description du problème
À partir de ces indices, j’ai conclu que ce n’était pas un souci DNS/réseau mais un souci côté serveur web (Apache).  

L’hypothèse était qu’Apache cherchait un mauvais fichier d’accueil (index), ce qui expliquerait l’erreur “Not Found” alors que le dossier contient bien une page.  

En vérifiant la configuration du vhost `www-woodytoys-lab.conf`, j’ai trouvé la cause : la directive `DirectoryIndex` était définie sur `home.html` alors que le fichier réellement présent dans le répertoire du site est `index.html`.

<img width="1540" height="910" alt="Capture d’écran 2025-12-15 153507" src="https://github.com/user-attachments/assets/589da0ec-5348-4b55-9f2f-17abaea25663" />

## 4. Proposition de solution
J’ai corrigé le vhost en remplaçant `DirectoryIndex home.html` par `DirectoryIndex index.html`.  

Ensuite, j’ai redémarré Apache avec `apache2ctl restart` pour appliquer la modification.  

Pour valider, j’ai relancé le test depuis le PC “atelier” avec `links http://www.woodytoys.lab` et la page s’affichait correctement.

<img width="1842" height="1037" alt="Capture d’écran 2025-12-15 153841" src="https://github.com/user-attachments/assets/66313eb2-be41-481c-8d5b-30ee72e81d85" />


***
