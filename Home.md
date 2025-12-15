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

Si tu veux, je peux aussi te le reformater en “copier/coller direct” dans le wiki (avec les titres exactement comme dans le template), et je peux ajouter une mini section “preuves” en fin de chaque partie avec “Capture X” pour que ça colle au style demandé.

[1](https://[dev](https://dev.to/supcik/guide-de-redaction-de-rapports-pour-les-etudiants-2g2k).to/supcik/guide-de-redaction-de-rapports-pour-les-etudiants-2g2k)
[2](https://www.scribbr.fr/memoire/exemples-de-problematique/)
[3](https://fr.smartsheet.com/sites/default/files/2024-02/IC-Project-Debrief-Report-Example-11408_FR.PDF)
[4](https://www.univ-orleans.fr/upload/public/2021-11/rapport_19-20_demagny_emilie_japon.pdf)
[5](https://wiki.teluq.ca/wikitedia/index.php/Exemple_r%C3%A9solu)
[6](https://proredaction.com/rapport-de-stage/problematique-rapport-de-stage/)
[7](https://www.iasa-france.com/structurer-efficacement-son-rapport-dintervention-technique-les-etapes-cles/)
[8](https://www.scribbr.fr/memoire/exemple-analyse-du-probleme/)
[9](https://accros.etsmtl.ca/rapports/findetudes/rapport_fin_etudes/guide_redaction.pdf)
[10](https://installations.mediciportal.com/rapport-dincident-informatique-exemple-word/)
[11](https://blog.hubspot.fr/service/rapport-incident)
[12](http://www.ingveh.ulg.ac.be/uploads/education/misc/REDIGER_UN_RAPPORT_TECHNIQUE.pdf)
[13](https://olympiade.mediciportal.com/exemple-dun-rapport-de-panne-guide-complet/)
[14](https://www.irege.univ-smb.fr/wp-content/uploads/2020/11/Rapport_AF_final_synthese_DFR_170120.pdf)
[15](https://www.etudierenhainaut.be/documents/isips/2022-2023/Guide_de_r%C3%A9daction.pdf)
[16](https://tendance.merkaato.com/rapport-dincident-technique-bonnes-pratiques-et-exemple-a-utiliser/)
[17](https://www.isfsc.be/wp-content/uploads/2022/04/fiches_UE_EMU_BLOC1_Q1_Q2.pdf)
[18](https://loop.gel.ulaval.ca/fileadmin/documents/Liens_utiles/Guide_redaction_V2004.pdf)
[19](https://sfp73.fr/wp-content/uploads/2024/10/2-Rapport.pdf)
[20](https://wedc-knowledge.lboro.ac.uk/resources/booklets/G009FR-La-redaction-d-un-rapport-le-guide-online.pdf)