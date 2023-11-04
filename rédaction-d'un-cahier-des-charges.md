##  Cahier des Charges - Surveillance de Sites Web

## Présentation du client 
M. Geraldine Durant est une développeuse web full stack depuis pas mal d’année , elle est a son propre compte et prose ses service a des particuliers.
M. Durant développe non seulement des sites web pour ses clients, mais elle assure
aussi leur mise en production et leur maintenance.
## Présentation du projet 
Notre mission consistera à développer une application de surveillance de sites web , Cette application vise à aider notre cliente à centraliser les différents site dont elle s’en occupe .  
dans le but d'améliorer l'efficacité de la maintenance et  la surveillance de ces  sites web hébergés sur différentes plates-formes.
## Objectif du client
Elle aimerait  gagne en temp dans ses  différentes activités  pour pouvoir se consacre  plus vers du développement  web et pouvoir mettre ce temps gagne à la rechercher de d’autre clients potentiel . 
## Intervenants
Ce  projet serait réaliser par les  étudiants en 2 -ème bachelier TI et serait encadres par leur  professeurs  du département informatique. Pour offrit des services auprès de M. Durant
## Public cible et utilisateur 
L’application développer sera à des fin personnel celui de la cliente 
## Demandes fonctionnelles
L’outil développer devra avoir ou être à mesure de : 
** Tableau de Bord **
Qui doit remplir les différents critères listes ci-dessous
* Afficher la liste de tous les sites surveillés.
* Pour chaque site, indiquer son état : "Joignable", "Fonctionnement avec performances suffisantes" ou "Problème à résoudre".
* Faciliter l'identification des sites nécessitant une attention particulière.
**Surveillance des Sites**
L’application doit être en mesure de détecter les potentielles erreur que peut rencontrer les sites lors de leur fonctionnement tels que :
* Détecter les problèmes erreurs HTTP 500
*détecter  des indicateurs de performance (délai de chargement de la page)
*détecter problèmes de serveur ou de connectivité IP.

**Interface en Ligne de Commande**
Doit avoir un interface a ligne de commande en fin d’ interagir avec les différents sites qui lui permettra de vérifier :
*le nombre de port ouverts sur le serveur
*le temps de chargement de la page d’accueil de chaque site 

**Configuration des Tests**
Qui lui permettant d’avoir un suivis générale sur les modification à apporter sure les site :
* Permettre la configuration des tests pour chaque site.
* Définir les tests à appliquer, les méthodes de surveillance et les données à conserver dans l'historique de performance et de disponibilité.

**Notifications**
En cas de problème la cliente doit recevoir des notification depuis son poste de travail lorsqu’ elle est au bureau  , on doit également prévoir en cas de son absence ou pendant les weekend un système de notification qu’elle reçois soit pas SMS ou par MAIL lui indiquant le problème pour qu’elle puisse intervenir le plus rapidement possible  

## Contraintes
Vue que la cliente est une développeuse web full stack elle a demandé que l’application soit essentiellement corder en python qui est le langage dont elle utilise au quotidien et souhaite également pouvoir faire le suivi de l’application une fois mise en production .


## Charte graphique / ergonomie 
La cliente aimerai avoir articulairement  une interface utilisateur simple et efficace . elle aime travaille en console et souhaite que l’interface principale soit un utilitaire en ligne de commande .
Par contre, une interface graphique sur un écran externe peut être un plus (par exemple,
un Dashboard affichant de l'état des sites

## Enveloppe budgétaire 
La cliente devra prévoir un  budget alloué   de 6400€ pour le projet ,  les intervenant seront payer 128€ /h en raison du cout total d’heure qui est de  50h  ,  dont on souhaiterai avoir un avancement  de 2000€ puis 2000€ en milieu du projet  et le reste sera rendu lors de livraison  du produit final.
## Planification 
Le projet se dérouleront sur la période d’un mois , par itération d’une semaine elle donnera lieu un bref aperçue de l’état d’avènement . qui aura lieux chaque jeudi durant toute la durée du projet à 15h et un ajustement des demande en fonction de l’avancement .
## Prototype MVP
La première itération ,  permettra juste de regrouper les sites et de les afficher en console et faire un ping pour avoir les information sur leur  état s’ils sont actifs ou pas 



