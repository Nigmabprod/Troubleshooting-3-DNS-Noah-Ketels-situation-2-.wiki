< Troubleshooting 3, Situation 2 >  
Auteur(s) : Noah Ketels  
Date : 15/12/2025  
Usage des IAGs : Utilisée uniquement pour m’aider à rédiger le rapport.

## 1. Bug Report
Dans le labo GNS3, j’ai démarré les machines (DHCP, résolveur DNS, SOA et serveur WWW) puis j’ai testé le site **www.woodytoys.lab** depuis le PC “atelier”. (On voit le test via links sur la capture 4.) [file:attached_image:1]  

Le nom de domaine se résolvait bien et la machine répondait au ping, donc a priori le réseau et le DNS étaient OK. (Le ping renvoie bien 192.168.0.4 et aucune perte.) [file:attached_image:1]  

Par contre, quand j’essayais d’ouvrir le site avec links, au lieu d’avoir la page d’accueil, j’avais une page d’erreur “Not Found / 404”. [file:attached_image:1]  

## 2. Collecte des symptômes
- Outil : `ping`  
  - Machine / commande : PC “atelier” → `ping www.woodytoys.lab` [file:attached_image:1]  
  - Résultat attendu : si DNS + connectivité OK, je reçois des réponses ICMP [file:attached_image:1]  
  - Résultat obtenu : je reçois des réponses de 192.168.0.4, 0% de pertes [file:attached_image:1]  
  - Ce que j’en déduis : le nom de domaine pointe vers la bonne IP et le serveur est joignable sur le réseau, donc ce n’est probablement pas un souci de câblage/routage/DNS. [file:attached_image:1]  

- Outil : `links`  
  - Machine / commande : PC “atelier” → `links http://www.woodytoys.lab` [file:attached_image:1]  
  - Résultat attendu : voir le contenu du site (page d’accueil) [file:attached_image:1]  
  - Résultat obtenu : page “Not Found” [file:attached_image:1]  
  - Ce que j’en déduis : le serveur web répond (donc Apache tourne), mais il ne trouve pas ce qu’il doit servir comme page d’accueil. [file:attached_image:1]  

- Outil : vérification du contenu du dossier web (`ls`)  
  - Machine / commande : sur la VM “www”, je vais dans `/var/www/html/www` et je liste les fichiers [file:attached_image:1]  
  - Résultat attendu : un fichier du style `index.html` [file:attached_image:1]  
  - Résultat obtenu : je vois bien `index.html` dans le dossier [file:attached_image:1]  
  - Ce que j’en déduis : la page existe bien, donc si Apache renvoie “Not Found”, c’est possiblement qu’il cherche un autre nom de fichier par défaut. [file:attached_image:1]  

## 3. Identification et description du problème
À ce stade, tout indiquait que le souci venait du serveur WWW (pas du réseau). (Ping OK + erreur 404 via links.) [file:attached_image:1]  

En regardant la conf du vhost Apache `www-woodytoys-lab.conf`, j’ai remarqué que la directive `DirectoryIndex` était réglée sur `home.html`. [file:attached_image:1]  

Or, dans le dossier du site, le fichier présent s’appelle `index.html` et pas `home.html`, donc Apache cherchait un fichier qui n’existait pas → d’où le “Not Found”. [file:attached_image:1]  

## 4. Proposition de solution
J’ai corrigé la configuration en remplaçant `DirectoryIndex home.html` par `DirectoryIndex index.html` dans `www-woodytoys-lab.conf`. [file:attached_image:1]  

Ensuite, j’ai redémarré Apache avec `apache2ctl restart` pour que la modification soit prise en compte. [file:attached_image:1]  

Pour valider, j’ai relancé exactement le même test qu’au début depuis “atelier” (commande links sur l’URL), et cette fois la page du site s’affichait correctement. [file:attached_image:1]  