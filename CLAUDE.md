# CLAUDE.md

Consignes pour Claude Code dans ce dépôt.

## Projet

Galactic-Dangerous est une application web pour Elite Dangerous, à mi-chemin entre Inara et
Spansh : base de données collaborative des systèmes, planètes et stations, recherche de trajets
commerciaux, trajets privés et journaux de commandant.

**État : cadrage terminé, aucun code applicatif.** Ne pas démarrer le développement sans demande
explicite.

## Documents de référence

- `docs/cadrage-v1.md` : périmètre et décisions de la V1. À lire avant toute fonctionnalité, et à
  mettre à jour quand une décision change.
- `docs/politique-confidentialite.md` : brouillon et conséquences pour le développement. À lire
  avant de toucher aux comptes, aux journaux ou à toute donnée personnelle.
- Wiki GitHub : documentation fonctionnelle publique, pour les utilisateurs, les contributeurs et
  ceux qui veulent déployer leur propre version.

## Stack prévue

Symfony 8.2, PHP 8.5, MariaDB, Twig, Symfony UX (Turbo/Stimulus), AssetMapper (ni Node ni
Webpack), Docker. En production : conteneurs sur un VPS, derrière un Apache existant.

## Règles à respecter

- Échanger en français avec le mainteneur. Interface de la V1 en anglais.
- Aucun texte d'interface en dur : toujours le système de traduction de Symfony.
- Données du jeu stockées sous leur nom anglais.
- Hiérarchie : système → planète (facultative) → station → marché.
- Toute donnée de jeu modifiable est historisée avec sa date et sa provenance (`USER` ou
  `EDDN`). L'auteur d'une modification n'est jamais affiché publiquement.
- Trajets et journal commercial strictement privés. Entrées du journal de commandant privées par
  défaut.
- Dates en UTC.
- Pas de service tiers de suivi, de CAPTCHA ou de polices : tout est hébergé sur le site.
- EDDN est prévu après la V1.

## Dépôt

- Projet public sous licence MIT : ne jamais commiter de secret ni de donnée personnelle
  d'utilisateur.
- Pas d'en-tête de licence dans les fichiers sources : le fichier `LICENSE` suffit.
