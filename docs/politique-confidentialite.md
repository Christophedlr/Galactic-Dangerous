# Politique de confidentialité : brouillon

> Brouillon du 25 décembre 2026, à relire avant la mise en ligne. Il ne remplace pas l'avis
> d'un juriste. Les champs `[À COMPLÉTER]` et la partie « Notes internes » ne doivent pas
> être publiés tels quels. À traduire en anglais pour la V1.

## Texte à publier

### Qui est responsable de vos données ?

Galactic-Dangerous est édité par Christophe Daloz - De Los Rios, particulier, à titre
non professionnel.
Pour toute question sur vos données : [À COMPLÉTER : adresse e-mail de contact].

### Quelles données utilisons-nous, pourquoi et combien de temps ?

| Données | Pourquoi | Base légale | Durée |
|---|---|---|---|
| Adresse e-mail, nom de CMDR, mot de passe (haché) | Créer et gérer votre compte | Exécution du service demandé | Durée de vie du compte |
| Trajets, journal commercial, journal de commandant | Fournir ces fonctions | Exécution du service demandé | Jusqu'à leur suppression ou celle du compte |
| Lien entre votre compte et vos modifications de la base | Lutter contre le vandalisme et les abus | Intérêt légitime : préserver la fiabilité de la base | 12 mois après la modification |
| Signalements | Modérer les contenus publics | Intérêt légitime : protéger les utilisateurs | 12 mois après leur traitement |
| Adresse IP et date de connexion | Sécurité et identification légale des auteurs de contenus | Obligation légale | 1 an après la connexion |
| Nom de CMDR et identifiant, après fermeture du compte | Identification légale des auteurs de contenus | Obligation légale | 1 an après la fermeture |
| Adresse e-mail, après fermeture du compte | Identification légale des auteurs de contenus | Obligation légale | 5 ans après la fermeture |

L'adresse e-mail, le nom de CMDR et le mot de passe sont nécessaires pour créer un compte.
Sans eux, vous pouvez consulter le site, mais pas y contribuer.

### Qu'est-ce qui est public ?

- Les données de jeu que vous ajoutez et leur historique. Votre nom n'y apparaît jamais :
  seule la mention `USER` est affichée.
- Les entrées de votre journal de commandant que vous choisissez de rendre publiques, avec
  votre nom de CMDR. Les moteurs de recherche peuvent les référencer et en garder une copie
  quelque temps après leur suppression.

Vos trajets et votre journal commercial ne sont visibles que par vous sur le site.

### Qui peut accéder à vos données ?

- Les administrateurs du site, dans la limite de leurs missions.
- OVH SAS, 2 rue Kellermann, 59100 Roubaix, France, qui fournit le serveur. Il est situé à
  Gravelines, en France.
- Notre prestataire d'envoi d'e-mails : [À COMPLÉTER : OVH si l'adresse de contact y est créée].
- Les autorités, lorsque la loi l'impose.

Nous ne vendons pas vos données et ne les utilisons pas à des fins publicitaires.
[À COMPLÉTER : préciser tout transfert hors de l'Union européenne, ou indiquer qu'il n'y en
a pas.]

### Que se passe-t-il si vous supprimez votre compte ?

Votre profil, vos trajets et vos journaux sont supprimés, et vos modifications ne sont plus
reliées à votre compte. Les données de jeu restent, sans lien avec vous. Seules les données
que la loi impose de conserver sont archivées à part, pour les durées indiquées plus haut.

### Âge minimum

Il faut avoir au moins 15 ans pour créer un compte. La consultation est libre.

### Cookies

Nous utilisons uniquement les cookies nécessaires au fonctionnement du site : connexion,
sécurité et choix de la langue. Ils ne demandent pas votre consentement. Il n'y a ni publicité
ni suivi.

### Vos droits

Vous pouvez demander l'accès à vos données, leur rectification, leur effacement, la limitation
de leur utilisation et leur portabilité. Vous pouvez aussi vous opposer aux traitements fondés
sur l'intérêt légitime. Écrivez à [À COMPLÉTER : adresse e-mail de contact].

Si la réponse ne vous convient pas, vous pouvez adresser une réclamation à la CNIL :
<https://www.cnil.fr/fr/plaintes>.

### Modifications

Dernière mise à jour : [À COMPLÉTER]. Tout changement important sera annoncé sur le site.

---

## Notes internes (ne pas publier)

### À vérifier avant la mise en ligne

1. **Conservation légale.** Les durées de 1 an et 5 ans viennent de l'article L. 34-1, II bis
   du code des postes et des communications électroniques, auquel renvoie l'article 6 de la
   LCEN, tels que cités par le Conseil d'État (30 juin 2023, n° 459724). À confirmer :
   - la version en vigueur, sur Légifrance (non consultable automatiquement) ;
   - que le site est bien « hébergeur » des contenus publiés par ses utilisateurs, donc
     concerné. C'est l'hypothèse prudente retenue ici.
2. **Mentions légales.** Page distincte et obligatoire (LCEN, article 1-1).
   - Régime normal d'un particulier : nom, prénoms, domicile et téléphone publiés.
   - Éditeur non professionnel : il peut ne publier que le nom, l'adresse et le téléphone de
     son hébergeur, s'il lui a transmis son identité. C'est le régime à retenir pour ne pas
     publier de domicile ; afficher le nom réel reste un choix.
   - Ce régime se perdrait dès une contrepartie économique (publicité, affiliation, vente).
   - À compléter : téléphone d'OVH, à prendre sur son site officiel.
3. **Âge minimum.** 15 ans, seuil français du consentement seul aux services en ligne (CNIL).
   Case à cocher à l'inscription, sans collecter la date de naissance. L'interdiction des
   réseaux sociaux aux moins de 15 ans a été censurée (Conseil constitutionnel, 14 août 2026,
   n° 2026-911 DC), mais un nouveau texte est annoncé pour le printemps 2027 : à suivre.

### Conséquences pour le développement

- Ne demander ni nom réel, ni adresse, ni téléphone, ni date de naissance.
- Suppression de compte : archiver à part les seules données imposées, accès restreint, puis
  purge automatique à échéance.
- Tâche planifiée pour toutes les purges (12 mois, 1 an, 5 ans), sauvegardes comprises.
- Protection contre les robots sans service tiers (champ piège, limitation du nombre
  d'essais) : pas de transfert de données ni de bandeau de consentement.
- Polices et scripts hébergés sur le site, pas chez Google.
- Lien vers cette politique sur le formulaire d'inscription et en pied de page.
- Avertissement sur l'indexation au moment de rendre une entrée publique.
- EDDN : ne pas enregistrer l'identifiant d'expéditeur contenu dans les messages.

### Sources

- CNIL, information des personnes :
  <https://www.cnil.fr/fr/conformite-rgpd-information-des-personnes-et-transparence>
- CNIL, cookies :
  <https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies/que-dit-la-loi>
- CNIL, droits numériques des mineurs :
  <https://www.cnil.fr/les-droits-numeriques-des-mineurs>
- Mentions légales d'un site (cabinet d'avocat) : <https://www.simonnetavocat.fr/?p=278538>
- Conseil d'État, 30 juin 2023, n° 459724 :
  <https://www.conseil-etat.fr/fr/arianeweb/CE/decision/2023-06-30/459724>
