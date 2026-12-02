# Morgane medium — boutique et services · Studio Niko Design

**Static storefront · Customer-controlled contact · Optional Cloudflare D1 administration**

[![Licence](https://img.shields.io/badge/license-restricted-lightgrey)](LICENSE.md) · [Sécurité](SECURITY.md) · [English overview](#english-overview)

## Architecture

```mermaid
flowchart TD
 Visitor[Visitor] --> Static[Static storefront and tools]
 Static --> Contact[Locally prepared contact request]
 Manager[Authorized manager] --> Worker[Configured Worker]
 Worker --> D1[Settings and revision in D1]
 D1 --> Public[Published settings]
 Public --> Static
```

| Source | Fonction constatée |
| --- | --- |
| [assets/request.js](assets/request.js) | Préparation et copie locale des demandes |
| [assets/admin.js](assets/admin.js) | Interface de gestion |
| [worker/index.js](worker/index.js) | Autorisation, validation JSON et révisions anti-écrasement |
| [package.json](package.json) | Construction et génération des migrations |

**État des paiements :** le parcours documenté prépare une demande, sans encaissement ni réservation automatique. Aucune intégration Stripe, PayPal ou Wero opérationnelle n'est établie dans les composants commerciaux inspectés. Ne pas annoncer une commande payée ou un stock confirmé sur la seule préparation du message.

Site statique français : accueil féerique, boutique de Morgane, Tarot de Morgane, Œil d’Hermès de Morgane et guide de 20 pierres.

## Pages
- `/` : accueil
- `/boutique/` : neuf créations, photos et prix repris du dépôt original ; préparation de demande de commande, sans paiement en ligne.
- `/tarot/` : application Tarot de Morgane, 78 arcanes et lecture locale ; IA facultative via clé personnelle selon l’interface existante.
- `/horus/` : intégration de l’Œil d’Hermès rebaptisée Œil d’Hermès de Morgane à la demande du propriétaire. Calculs locaux et grimoire ; IA facultative via clé personnelle.
- `/lithotherapie/` : 20 fiches avec recherche, filtres, références minéralogiques et entretien ; symbolique distinguée des propriétés physiques.

## Lancer
`python3 -m http.server 8000` puis ouvrir le serveur local. Aucun build n’est nécessaire.

## État commercial
Le site reprend les tarifs existants sans inventer de stock. Les demandes se copient pour transmission en message privé à Morgane ; aucun message n’est envoyé automatiquement et aucun paiement n’est encaissé. Le lien de contact de Morgane, l’identité légale et les modalités commerciales restent à fournir avant ouverture commerciale complète.

## Origines
- Boutique : Nikoju1977/Boutique-morgane
- Tarot : Nikoju1977/tarot-de-niko ; licence conservée dans tarot/LICENSE
- Grimoire : Nikoju1977/oeil-hermes ; crédits Lyssa Jung et Niko conservés
- Illustration de forêt : création générée pour Morgane medium.

Les fonctions IA restent optionnelles, sans clé serveur intégrée ni promesse de fonctionnement sans compte fournisseur. Ne jamais ajouter de secret au dépôt.

## Aperçu hébergé
Le dossier `dist` est généré avec `npm run build` pour la publication Sites. Les pages à la racine restent utilisables comme vitrine statique sur GitHub Pages ; la gestion et les informations enregistrées nécessitent l’hébergement Worker.

## Compléments Morgane
- `/consultation/` : présentation de la consultation médium, questions fréquentes et préparation de demande. Aucune réservation ni envoi automatique.
- `/morgane/` : présentation de l’univers sans biographie inventée.
- `/contact/` : préparation de message, copie locale.
- `/confidentialite/` : fonctionnement des formulaires, stockage local et services externes.
Les noms visibles des outils sont au nom de Morgane. Les crédits des applications sources et leur licence restent conservés dans la documentation. Les tarifs, modalités exactes et coordonnées des consultations doivent être fournis par Morgane.

## Gestion autonome
`/admin/` permet de modifier la présentation, les contacts, les modalités et les prestations avec prix, durée et visibilité. Les changements sont enregistrés dans Cloudflare D1 et lus par les pages du site. Authentification ChatGPT et autorisation serveur : propriétaire identifié par `SITE_OWNER_EMAIL` (variable privée), ou compte de gestion enregistré par le propriétaire. Le compte de Morgane doit aussi recevoir l’accès au site dans les réglages de partage. Aucun e-mail d’invitation n’est envoyé par l’application.

`npm run db:generate` produit les migrations ; `npm run build` construit le Worker et les assets. Les données D1 ne sont pas remplacées lors d’une publication. Les formulaires visiteurs ne sont pas stockés : ils préparent une demande, avec ouverture d’e-mail ou WhatsApp si ces coordonnées ont été renseignées. Un lien d’agenda existant peut être publié.

Un compte de gestion désigné par le propriétaire peut aussi être autorisé par la variable privée `SITE_MANAGER_EMAIL`. Le compte doit rester autorisé dans le partage du site ; sa révocation s’effectue également dans ces réglages.


## Qualification proposée

Sur des produits et comptes fictifs, vérifier l'affichage des prix, la copie des demandes, les coordonnées configurées, la révision concurrente et l'exclusion des champs privés des réponses publiques. L'autorisation Worker dépend d'en-têtes d'identité de la plateforme d'hébergement : la frontière de confiance doit être vérifiée dans l'environnement réel avant d'ouvrir l'administration. Ne pas exposer le Worker hors de cette frontière sans authentification adaptée.

Les fonctions de tarot et de lithothérapie sont des contenus culturels ou symboliques, non des soins ou des prédictions vérifiées. Les modalités commerciales, obligations légales et droits sur les illustrations et contenus restent à contrôler avant exploitation. Aucun test, paiement, message, appel fournisseur ou déploiement n'a été exécuté pour cette révision.

## English overview

Morgane medium is a static storefront with local request preparation, optional cultural tools and configurable services. A separately configured Worker and D1 database provide settings administration with revision checks. No payment processing or automated booking was established in the inspected commercial components. Hosting identity and authorization boundaries require qualification. Existing component credits and licenses remain applicable. No new runtime or commercial validation was performed.

[Notice de droits](LICENSE.md) : droits réservés pour les contributions originales concernées ; les licences spécifiques et droits tiers prévalent.

## Distribution reproductible — 2 décembre 2026

La racine est la source de référence pour la vitrine statique ; `dist/` est la distribution générée pour Sites et le Worker. Ne pas modifier manuellement les copies ni retirer ce dossier sans vérifier les deux modes de publication. Après une modification, exécuter `npm run build` puis vérifier `git diff -- dist` et enregistrer les changements générés avec les sources. La CI contrôle désormais que la reconstruction ne modifie aucun fichier versionné de `dist` et ne crée aucun fichier non suivi. Ce contrôle ne valide pas les services d'hébergement ni les transactions commerciales.
