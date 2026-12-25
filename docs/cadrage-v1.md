# Galactic-Dangerous : cadrage de la V1

> Statut : fonctionnalités et visuel validés, aucun développement démarré.
> Dernière mise à jour : 25 décembre 2026.

## Objectif

Application web pour Elite Dangerous, à mi-chemin entre Inara et Spansh : une base de
données collaborative des systèmes et planètes, avec un module dédié au commerce.

La V1 est un premier socle fonctionnel, alimenté **uniquement à la main**.

## Périmètre de la V1

### 1. Comptes

- Inscription ouverte à tous, à partir de 15 ans.
- Rôles utilisateur et administrateur.
- Consultation libre sans compte (recherche de trajets comprise).
- Contribution réservée aux comptes validés, avec adresse e-mail vérifiée.
- Protection contre les inscriptions automatisées, sans bloquer les moteurs de recherche :
  toutes les pages accessibles à un invité sont indexables (`robots.txt`, sitemap). Les pages
  privées ne le sont pas.

### 2. Base de données galactique

- Systèmes, planètes, stations, et marchés (marchandises, prix d'achat et de vente).
- Plateformes d'atterrissage disponibles et leur taille, quand l'information est connue.
- Tout utilisateur inscrit peut ajouter des données et corriger celles des autres.
- Publication immédiate, sans modération préalable.
- Hiérarchie : système → planète (facultative) → station (orbitale ou au sol) → marché.
  Les marchés et les plateformes appartiennent à la station.
- Navigation inspirée d'Inara : la page d'un système liste ses planètes et leurs stations ;
  la page d'une station donne ses informations, dont la plus grande plateforme, et l'accès
  à son marché.
- La page d'un système affiche une carte des systèmes voisins. Un clic sur l'un d'eux ouvre sa
  fiche dans le même onglet.
- La distance à l'étoile est enregistrée pour chaque planète et chaque station.

Les coordonnées X/Y/Z des systèmes sont nécessaires pour calculer les distances.

#### Historique

- Toutes les données sont historisées : prix, distance à l'étoile, plateformes, etc.
  Seule exception : la création d'un système ou d'une planète.
- L'historique est public et librement accessible : anciennes valeurs, date du changement
  et provenance.
- La provenance affichée est uniquement `USER` (manuelle) ou `EDDN` (automatique), jamais
  l'identité de l'utilisateur.
- L'auteur d'une modification est conservé en interne, visible des seuls administrateurs,
  pour traiter le vandalisme, sous réserve du respect du RGPD :
  - finalité limitée à la lutte contre les abus, annoncée dans la politique de
    confidentialité ;
  - lien avec le compte effacé après 12 mois et à la
    suppression du compte ; la donnée de jeu, elle, reste.
- Un administrateur peut rétablir une ancienne valeur.

### 3. Recherche de trajets commerciaux

- Types de trajet : aller simple et aller-retour.
- Critères demandés : trajet le plus rentable, trajet le plus court, distance maximale.
- Deux distances toujours distinguées et affichées :
  - entre systèmes, d'étoile à étoile, comme dans le jeu (années-lumière) ;
  - entre l'étoile et la destination dans le système (secondes-lumière).
- Distance maximale à l'étoile, pour réduire le temps de trajet.
- Taille de plateforme requise, quand l'information est connue.
- Critères propres au joueur : capacité de soute et budget maximal.
- Ancienneté maximale des prix.
- Les résultats sont accompagnés d'une carte. Un clic sur un système y ouvre sa fiche dans un
  nouvel onglet, pour ne pas perdre la recherche en cours.
- La recherche ne porte que sur les données présentes en base.

### 4. Trajets privés

Visibles uniquement par leur auteur. Pour chaque trajet :

- départ et arrivée ;
- marchandise et quantité ;
- prix d'achat et prix de vente unitaires ;
- différentiel unitaire et différentiel total (calculés).

Les prix sont figés dans le trajet : une mise à jour du marché ne modifie
pas les trajets passés.

### 5. Journal de commandant

- Écrit à la main, à but RP, mais au contenu libre.
- Le CMDR peut le rendre public, entièrement ou partiellement.
- Visibilité choisie entrée par entrée (pas de passages masqués dans une entrée).
- Entrées privées par défaut.
- Dates réelles, suivies de l'année du jeu entre parenthèses : 25 December 2026 (3312).
- Une entrée publique peut être signalée à un administrateur (menaces, insultes, etc.).

### 6. Journal commercial

- Généré automatiquement : une synthèse par jour d'activité commerciale.
- Les jours sont découpés en UTC, comme l'heure du jeu.
- Calculé à partir des trajets privés du jour.
- Totalement privé.

### 7. Identité visuelle

- Direction retenue : **carte galactique**. Bleu nuit et tons froids, orange réservé aux
  actions et aux chiffres importants.
- Maquette validée (système, station et marché, recherche de trajets, journaux) :
  <https://claude.ai/artifact/XcRtvqWqGvNDJ2kCRohmtc> (lien privé).

## Langue

- Site multilingue à terme.
- V1 en anglais.
- Tous les textes d'interface passent par le système de traduction de Symfony dès le départ.
- Données du jeu (marchandises, types de stations, etc.) stockées sous
  leur nom anglais, comme dans EDDN et EDMC, et traduites seulement à l'affichage.

## Données personnelles

- Politique de confidentialité : brouillon dans `docs/politique-confidentialite.md`, avec ses
  conséquences pour le développement.
- Page de mentions légales à prévoir.

## Technique

- Symfony 8.2 et MariaDB.
- PHP 8.5 dans Docker (8.5.14 au moment du cadrage), version identique en développement et
  en production. Les correctifs de sécurité de la branche 8.5 sont suivis.
- Twig, Symfony UX (Turbo/Stimulus) et AssetMapper.
- Déploiement par conteneurs Docker sur le VPS existant, derrière l'Apache qui sert déjà
  de point d'entrée aux autres services (Mantis, Gitea, bientôt Redmine).
- Ressources du VPS jugées suffisantes, avec passage à une offre supérieure si besoin.

## Prévu après la V1

- **EDDN** : écoute permanente et entièrement automatisée du flux, pour les systèmes déjà
  enregistrés en base. EDDN est considéré comme la source de vérité, car ses données
  proviennent de logiciels qui lisent celles du jeu.
  - Une donnée EDDN plus récente remplace la donnée présente, même saisie à la main.
  - Tant qu'EDDN ne fournit rien de plus récent, la dernière donnée présente fait foi, y
    compris une correction manuelle.
- Recherche de boucles commerciales à plusieurs étapes.
- Référence à une entrée du journal commercial, complète ou partielle, depuis le journal de
  commandant.
- Statistiques commerciales supplémentaires.
- Traductions de l'interface.

## Points à trancher

- Politique de confidentialité : adresse de contact à créer et points juridiques à vérifier.
