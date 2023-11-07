# Cahier des Charges - Surveillance de Sites Web

## Présentation du client
M. Geraldine Durant est une développeuse web full stack avec de nombreuses années d'expérience. Elle travaille en tant qu'indépendante et offre ses services à des particuliers. Outre le développement de sites web, M. Durant assure également leur mise en production et leur maintenance.

## Présentation du projet
Notre mission consiste à développer une application de surveillance de sites web. Cette application vise à aider notre cliente à centraliser la gestion des différents sites web dont elle a la charge. L'objectif est d'améliorer l'efficacité de la maintenance et de la surveillance de ces sites, qui sont hébergés sur différentes plates-formes.

## Objectif du client
L'objectif de M. Durant est de gagner du temps dans ses tâches actuelles afin de se concentrer davantage sur le développement web et d'utiliser le temps ainsi économisé pour la recherche de nouveaux clients potentiels.

## Intervenants
Ce projet sera réalisé par des étudiants en 2ème année de bachelier en Technologies de l'Informatique, sous la supervision de leurs professeurs du département informatique, afin de fournir des services à M. Durant.

## Public cible et utilisateur
L'application développée sera destinée à un usage personnel, principalement par la cliente.

## Demandes fonctionnelles
L'application à développer devra posséder les fonctionnalités suivantes:

**Tableau de Bord** 

Qui doit remplir les différents critères listes ci-dessous
- Afficher la liste de tous les sites surveillés.
- Pour chaque site, indiquer son état : "Joignable", "Fonctionnement avec performances suffisantes" ou "Problème à résoudre".
- Faciliter l'identification des sites nécessitant une attention particulière.

**Surveillance des Sites**

L'application doit avoir la capacité de repérer les éventuelles erreurs susceptibles de survenir lors du fonctionnement des sites, telles que
- Détecter les erreurs HTTP 500.
- Détecter des indicateurs de performance (délai de chargement de la page).
- Détecter des problèmes de serveur ou de connectivité IP.

**Interface en Ligne de Commande**

L'application doit offrir une interface en ligne de commande permettant d'interagir avec les différents sites, facilitant ainsi la vérification du:
- Nombre de ports ouverts sur le serveur.
- Temps de chargement de la page d'accueil de chaque site.

**Configuration des Tests**

L'application doit permettre la configuration des tests pour chaque site, y compris la définition des tests à appliquer, les méthodes de surveillance et les données à conserver dans l'historique de performance et de disponibilité.

**Notifications**

En cas d'incident, la cliente doit être notifiée sur son poste de travail lorsqu'elle est au bureau. De plus, en son absence ou durant les week-ends, un système de notification par SMS ou par e-mail doit être mis en place pour lui permettre d'intervenir rapidement.

### Contraintes
Étant une développeuse web full stack, la cliente a expressément souhaité que l'application soit principalement développée en Python, le langage qu'elle utilise au quotidien. De plus, elle souhaite avoir la possibilité de surveiller l'application une fois qu'elle sera en production.

### Charte graphique / ergonomie
La cliente désire une interface utilisateur simple et efficace, de préférence en ligne de commande. Toutefois, l'ajout d'une interface graphique sur un écran externe, telle qu'un tableau de bord affichant l'état des sites, est envisagé comme un ajout potentiellement bénéfique

### Enveloppe budgétaire
La cliente doit prévoir un budget alloué de 6 400 € pour le projet. Les intervenants seront rémunérés à hauteur de 128 € par heure, pour un total de 50 heures. Les intervenants souhaitent un paiement échelonné, avec un acompte de 2 000 € en début de projet, 2 000 € au milieu du projet, et le reste à la livraison du produit final.

### Planification
Le projet s'étendra sur une durée d'un mois, avec des itérations d'une semaine. Des réunions de suivi seront programmées chaque jeudi à 15h tout au long du projet, afin de permettre des ajustements en fonction de l'avancement.

## Prototype MVP
"Pour la première itération, l'objectif sera de regrouper les sites, de les afficher en ligne de commande et d'effectuer un ping pour obtenir des informations sur leur état, en vérifiant leur statut d'activité.
