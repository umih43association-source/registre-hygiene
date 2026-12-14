# Mon registre hygiène (UMIH 43, version de test)

Outil simplifié pour les très petites structures de la restauration : relevés de températures avec rappels quotidiens, photos des bons de livraison, des étiquettes et du menu du jour, et rapport imprimable pour un contrôle sanitaire.

- Un seul fichier `index.html`, sans serveur : les données restent sur le téléphone de l'utilisateur (IndexedDB).
- `manifest.webmanifest` et `sw.js` permettent l'ajout à l'écran d'accueil et l'usage hors connexion.
- Exigences reprises des textes officiels (arrêté du 21 décembre 2009, décret n° 2025-141, vade-mecums d'inspection DGAL).

Cet outil aide à tenir les enregistrements. Il ne remplace pas le plan de maîtrise sanitaire ni le GBPH.

## Version 5 : nouveaux modules

- **Viandes** : traçabilité (fournisseur, lot, agrément sanitaire, photo d'étiquette), température à réception selon le type de produit, génération de la mention d'origine à afficher (bœuf, veau, porc, agneau, volaille) selon le décret n° 2025-141 du 13 février 2025.
- **Nettoyage** : plan de nettoyage et désinfection modifiable (produit, concentration, temps de contact, fréquence) et journal des tâches réalisées.
- **Hygiène** : contrôles quotidiens (personnel, locaux) avec action corrective obligatoire en cas de « Non ».
- **Cuisine** : refroidissement, remise en température, décongélation, huile de friture (25 % de composés polaires).
- **Réglages** : formation à l'hygiène (14 h) ; le rapport imprimable intègre toutes ces rubriques.

Mise à jour : remplacer `index.html`, `sw.js` (version `registre-v6`), `README.md` et ajouter `logo-umih.png`, `icon-192.png`, `icon-512.png`, `manifest.webmanifest`.

## Version 7 : simplification de la saisie

- Étiquettes classées par **catégorie** (viandes, laitiers, pâtisserie, sauces…), avec filtre par catégorie dans le menu du jour.
- Bouton **« Enregistrer et photographier une autre étiquette »** pour enchaîner les étiquettes à la suite.
- **Allergènes** (14 à déclaration obligatoire) par plat, repris dans le rapport.
- **Barre de progression** de la journée sur l'écran d'accueil.

## Version 8 : impression A4

- Le rapport s'imprime et s'exporte en PDF au format A4 (marges 12 mm, en-têtes de tableaux répétés, photos réduites).
- **Menu du jour imprimable** (bouton « Imprimer le menu (A4) » sur le menu enregistré) : plats, allergènes et origine des viandes, avec le logo UMIH 43.
- Pour obtenir un PDF : « Imprimer / PDF », puis « Enregistrer au format PDF » (ordinateur, Android) ou Partager, « Enregistrer dans Fichiers » (iPhone).
