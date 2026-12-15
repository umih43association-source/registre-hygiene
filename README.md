# Hygipilot by UMIH 43 (registre d’hygiène et de traçabilité, version de test)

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

## Version 9 : allergènes, dictée, étiquettes de traçabilité

- **Allergènes en grille avec pictogrammes** : gluten, lait, œufs en premier (grandes tuiles), puis fruits à coque, poissons, moutarde, puis les autres. Les pictogrammes apparaissent aussi dans la liste des plats et sur le menu imprimable.
- **Dictée vocale** (bouton micro) pour le nom du plat et le nom du produit ; sur les navigateurs sans dictée intégrée, un rappel invite à utiliser le micro du clavier.
- **Étiquettes de traçabilité** depuis le menu du jour : bouton « Enregistrer et imprimer les étiquettes » ou « Étiquettes » sur un menu enregistré. Contenu : plat, date de préparation, date limite (à fixer par l'exploitant), allergènes en pictogrammes, origine des viandes et lots utilisés. Formats : 62 × 29 mm, 100 × 60 mm, planche A4. Impression via le navigateur (imprimante Wi-Fi, AirPrint, imprimante d'étiquettes ou PDF).

Mise à jour : remplacer `index.html`, `sw.js` (version `registre-v9`) et `README.md`.

## Version 9.1 : refonte visuelle

- Accueil en deux blocs (« Au quotidien », « Cuisine et hygiène ») : chaque module a sa couleur (températures en bleu, livraison en bleu marine, étiquettes en rouge UMIH, menu en bordeaux, viandes en brique, nettoyage en bleu ciel, hygiène en indigo, cuisine en ambre), sans vert.
- Chaque saisie s'ouvre en pleine page : bouton « Retour » (et bouton retour du téléphone), titre et bouton d'enregistrement aux couleurs du module, grand bouton fixe en bas de l'écran.
- Libellés de champs en petites capitales, champs blancs arrondis, bandeau d'information teinté.

## Version 10
- Étiquettes : type d’étiquette (préparation maison, décongélation, congélation, produit entamé) avec DLC calculée, règle et source officielle affichées (instruction DGAL/SDSSA/2022-430, arrêté du 21 décembre 2009).
- Classeur : registre exportable (PDF et fichier Excel/CSV), périodes 7 jours / 30 jours / 3 mois / 12 mois / dates, filtre par module.
- Classeur et Réglages au nouveau style, textes justifiés ; rubrique « Sources réglementaires ».
