# Alliance Bâtiments — site officiel

Site vitrine statique, sans dépendance de build : ouvrez [index.html](./index.html) directement dans un navigateur ou déployez le dossier sur un hébergement statique.

## Modifier le contenu

- Coordonnées, textes, prestations et galerie : [index.html](./index.html)
- Design, couleurs et responsive : [styles.css](./styles.css)
- Navigation mobile, filtres et formulaire : [script.js](./script.js)
- Visuel local principal : `assets/hero-architecture.png`
- Logo extrait de la couverture du diaporama fourni : `assets/official-logo.png`

Les images de la galerie sont des visuels illustratifs distants et portent une mention explicite. Remplacez leurs URLs dans `index.html` par les photos réelles des chantiers lorsque celles-ci sont disponibles.

## Formulaire

Le formulaire prépare un e-mail via le logiciel de messagerie de l’utilisateur et ne prétend pas confirmer une transmission automatique. Pour un envoi serveur réel et sécurisé avant mise en production, relier le formulaire à un service transactionnel ou à une route backend protégée (validation, anti-spam, limite de taille et stockage temporaire des pièces jointes), puis adapter le gestionnaire de soumission dans [script.js](./script.js).

## Mise en ligne

Le site est prêt pour un déploiement sur un hébergement statique et un futur nom de domaine. Idées à vérifier auprès d’un registrar avant toute recommandation définitive : `alliancebatiments.fr` et `alliance-batiments.fr`. Aucun achat de domaine n’est effectué par ce projet.
