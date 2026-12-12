# TSOME NE NYO

Application installable sur téléphone, utilisable hors ligne, construite à partir du fichier Excel TSOME_NE_NYO_2027_BB.xlsx (feuilles GROUPE 1 à GROUPE 9).

Chaque feuille GROUPE contient 10 pivots. Chaque pivot a 8 blocs de 10 grilles de 5 numéros (le pivot + 4 numéros), soit 80 grilles par pivot et 800 grilles par feuille (7 200 grilles pour les 9 feuilles). L'application affiche les feuilles comme dans Excel, permet de saisir le tirage officiel, repère les grilles gagnantes et leurs paires, tient les compteurs des pivots et analyse les numéros (écart, fréquence, chauds, froids, prédiction).

LOME-TOGO · Tel.: +22890399015 · Tel.: +22898708818

## Fichiers (tous au même niveau, sans dossier)

- index.html (l'application)
- manifest.webmanifest (nom et icône à l'installation)
- sw.js (fonctionnement hors ligne)
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png, favicon-32.png (icône verte et dorée)

## Mise en ligne sur GitHub Pages

1. Sur github.com, créez un dépôt public, par exemple `tsome-ne-nyo`.
2. Ouvrez le dépôt, touchez « Add file » puis « Upload files », choisissez les 9 fichiers ci-dessus et touchez « Commit changes ».
3. Allez dans « Settings » puis « Pages ». Sous « Build and deployment », choisissez « Deploy from a branch », la branche `main`, le dossier `/ (root)`, puis « Save ».
4. Après une à deux minutes, l'adresse apparaît en haut de la page « Pages ».

## Installation sur le téléphone

Ouvrez l'adresse, avec internet, une première fois. Attendez que la page soit entièrement affichée, puis :

- Android (Chrome) : menu ⋮ puis « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
- iPhone (Safari) : bouton Partager puis « Sur l'écran d'accueil ».

## Mise à jour

Remplacez `index.html` sur GitHub. Dans `sw.js`, changez `tsome2027-v2` en `tsome2027-v3` (puis v4, ...) pour que les téléphones prennent la nouvelle version à la prochaine ouverture avec internet.

## Importer des tirages

L'application contient déjà les 49 tirages LOTO Diamant 2026 (N°1298 à N°1346), chargés au premier lancement. La section « Importer des tirages » permet d'en ajouter d'autres : collez un tirage par ligne (par exemple `N°1347 07 45 90 12 33`) ou choisissez un fichier .csv ou .txt. Un tirage dont le numéro est déjà en mémoire est ignoré.

## Données

Le tirage saisi et la mémoire des compteurs sont gardés dans le navigateur du téléphone (clés propres à cette application, sans mélange avec LOTO AZARAKOR 3). Ils ne sont pas envoyés ailleurs et ne passent pas d'un appareil à l'autre.
