# Bienvenue sur la documentation de RoadsPlanner

## Le projet

Nous développons **RoadsPlanner**, une application de planification de road trips sous forme de **PWA** (Progressive Web App).  
L'objectif est de permettre de préparer un voyage confortablement sur ordinateur, puis de le retrouver et de l'adapter sur téléphone pendant la route.

Notre outil vise à répondre à ce besoin en offrant :

1.  Un **planning de road trip** centralisé (étapes, hébergements, activités, budget).

2.  Les **mêmes données sur tous les appareils** : le voyage est enregistré en ligne, l'ordinateur et le téléphone affichent la même chose.

3.  Un **partage du voyage** avec les autres participants, sans qu'ils aient à installer quoi que ce soit.

!!! note "Pas de mode hors ligne pour l'instant"
    Le fonctionnement hors ligne fait partie des besoins exprimés par nos [personas](personas.md), mais il n'a pas été retenu pour la première release, en accord avec l'enseignante. L'application s'installe comme une PWA ; sans réseau, elle affiche un écran « Pas de connexion Internet » et ne garde aucune donnée de voyage dans le navigateur. Le hors ligne reste une piste pour une version suivante.

## Fonctionnalités principales

### Planification des étapes
Une interface pour créer son itinéraire étape par étape (ville, dates, hébergement, activités), voir le trajet sur une carte et modifier le programme au fil du voyage.

### Budget
Un budget prévu par catégorie, les dépenses saisies en quelques secondes et le coût des hébergements et des activités repris automatiquement.

### Pendant le voyage
Le roadtrip en cours mis en avant, l'itinéraire ouvert dans Google Maps, Waze ou Plans depuis la position actuelle, et des notifications choisies par l'utilisateur.

### Partage
*   **Planning commun :** plusieurs personnes peuvent voir et modifier le même voyage.

*   **Invités :** des proches (famille, amis) peuvent être ajoutés au voyage pour le suivre (« Peut regarder ») ou y participer (« Peut modifier »).

*   **Regroupement :** le bouton « Klaxonner » donne rendez-vous au groupe.

## Contenu de cette documentation

Ce site a pour vocation de présenter notre **démarche de conception**. Vous y découvrirez :

*   **Le contexte et les besoins :** ce que les utilisateurs attendent d'une application de road trip.
*   **Les personas :** les trois profils d'utilisateurs qui ont guidé nos choix.
*   **Le comparatif technologique :** application cross-plateforme ou PWA installée.
*   **Le choix de la technologie :** pourquoi nous sommes partis sur une PWA.
*   **Le RGPD :** les premiers points à respecter pour la protection des données personnelles.
*   **L'accessibilité :** les règles à connaître et les bonnes pratiques pour rendre l'application utilisable par tous.
*   **L'organisation des dépôts :** ce que contient chaque dépôt de l'organisation GitHub.
*   **Les tests :** comment l'application est testée, et combien de tests la vérifient.
*   **Le suivi des tokens :** comment nous suivons notre consommation de tokens, jusqu'à notre outil Tok&Track.

Pour utiliser l'application, voir le [guide utilisateur](https://roadsplanner.github.io/guide-utilisateur-roadsplanner/).

---
*Projet réalisé dans le cadre de la SAÉ Roadtrip.*
