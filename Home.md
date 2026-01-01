# TroubleShooting Web 1
- Auteur(s) : _**Diego Ducamp**_
- Date : **01-01-26**


## 1. Bug Report

Le réseau étudié est composé des éléments suivants :
- un serveur DHCP basé sur le service dhcpd ;
- un serveur DNS resolver chargé de la résolution de noms ;
- un serveur DNS faisant autorité (NS) pour le domaine interne ;
- un serveur web identifié sous le nom www ;)
- deux postes clients configurés en DHCP : Direction et Atelier.

<img width="132" height="336" alt="clients" src="https://github.com/user-attachments/assets/9c1b55b7-0c5d-4579-9bfb-9f7c7fe882fd" />

<img width="151" height="575" alt="servers" src="https://github.com/user-attachments/assets/d1fb6adf-6962-4cfb-b842-db454fe00ca3" />

Contexte de l’intervention
L’entreprise Woodytoys a signalé un dysfonctionnement sur son infrastructure web.
Depuis une opération de maintenance récente, réalisée par un stagiaire, le comportement du serveur web est devenu instable et ne correspond plus à la configuration attendue.

Le serveur web héberge deux sites distincts :
- www.woodytoys.lab , correspondant au site principal de l’entreprise
- blog.woodytoys.lab, dédié au blog

Problème observé
Lors de l’accès à l’adresse blog.woodytoys.lab, le contenu affiché est celui du site principal (www.woodytoys.lab
) au lieu du blog attendu.
Ce comportement indique une anomalie dans la configuration du service, susceptible d’être liée à la configuration du serveur web.


## 2. Collecte des symptômes

La commande ip a permet de constater que le poste reçoit correctement une adresse IP appartenant au réseau 192.168.0.0/24.
Cela confirme que le serveur DHCP est opérationnel et que la configuration réseau de base du client est correcte.

<img width="804" height="362" alt="dhcpValideee" src="https://github.com/user-attachments/assets/777c8b6c-1c1a-4a35-be18-9d9557e04ac8" />

Le service DHCP fonctionne normalement.

---

Un test de résolution de noms est réalisé depuis le poste Direction à l’aide de la commande ping www.woodytoys.lab.

<img width="775" height="221" alt="image" src="https://github.com/user-attachments/assets/83964947-3c7b-4058-8fbe-9aa7d6645559" />

Le nom de domaine est correctement résolu vers l’adresse IP 192.168.0.4, et les réponses ICMP sont reçues sans perte de paquets.
Cela démontre que le serveur DNS est fonctionnel et que la résolution de noms s’effectue correctement pour le site principal.

---

La page d’accueil du site principal s’affiche correctement lorseque nous faisons links http://www.woodytoys.lab

<img width="902" height="212" alt="image" src="https://github.com/user-attachments/assets/dd788ca0-5d1d-41e0-a159-650c24647677" />

Mais lorsque nous essayons de lancer la page blog avec links http://blog.woodytoys.lab , c'est a nouveau la page d'acceuil qui est recue.

<img width="902" height="212" alt="image" src="https://github.com/user-attachments/assets/dd788ca0-5d1d-41e0-a159-650c24647677" />

---

Une vérification des ports en écoute sur le serveur web est réalisée à l’aide de la commande netstat.

<img width="868" height="144" alt="image" src="https://github.com/user-attachments/assets/672524af-59cc-4fc2-92bb-90a368f48943" />

Nous pouvons voir que;
- le port 80 (HTTP standard) est en écoute
- le port 8000 est également ouvert

Le port 8000 n’étant pas destiné à un accès utilisateur classique
 
---

Un dernier test est effectué en accédant explicitement au blog via le port 8000 : links http://blog.woodytoys.lab:8000

<img width="887" height="181" alt="image" src="https://github.com/user-attachments/assets/747da878-c795-4028-945b-e771bbca196d" />

Dans ce cas, le contenu du blog s’affiche correctement.
Cela indique que le blog est bien fonctionnel, mais qu’il n’est accessible que via un port spécifique, ce qui n’est pas acceptable pour un utilisateur final.

### Liste des outils :

- ip a,
- links,
- netstat,
- named -g, 
- ping, 
- logs apache


## 3. Identification et description du problème 

Les différents tests réalisés montrent que le site blog.woodytoys.lab n’est accessible qu’en précisant explicitement le port 8000 dans l’URL.
Lors d’un accès via le port HTTP standard (port 80), le serveur affiche systématiquement le contenu du site principal www.woodytoys.lab
, ce qui ne correspond pas au comportement attendu.

## 4. Proposition de solution 

Principe de la correction
Afin de permettre un accès normal au blog via son nom de domaine (blog.woodytoys.lab) sans devoir spécifier un port particulier, il est nécessaire de corriger la configuration du serveur web Apache.
La solution consiste à abandonner la virtualisation par port et à mettre en place une virtualisation par nom sur le port HTTP standard (port 80).

<img width="458" height="487" alt="image" src="https://github.com/user-attachments/assets/73cb7b1e-0395-4c51-9b02-7743c849e945" />

## 5. Verification de la solution 

on reecrit links http://blog.woodytoys.lab et nous pouvons alors voir que le blog se lance:

<img width="887" height="181" alt="image" src="https://github.com/user-attachments/assets/747da878-c795-4028-945b-e771bbca196d" />

sans devoir préciser de port supplémentaire.
Le site principal et le blog sont désormais correctement servis sur le port HTTP standard, chacun étant identifié par son nom de domaine respectif.

Conclusion ,
La solution proposée permet de rétablir un fonctionnement conforme aux bonnes pratiques de configuration web.
Elle améliore l’accessibilité du blog pour les utilisateurs finaux et assure une séparation correcte des sites hébergés sur le serveur Apache.


