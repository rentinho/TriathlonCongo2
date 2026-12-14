# Triathlon Congo

<img src="logo.png" alt="Logo Triathlon Congo" width="120">

Jeu de course 3D en WebGL (Three.js r128) : nage, moto et course à pied à travers la RDC.
Quentin Remacle doit sauver Quentiana. Personnages et obstacles en GLB réalistes, textures HD, zèbres, boutique avec essayage 3D, histoire en scènes 3D et réglage de qualité (Normale, Haute, Ultra).

## Lancer le jeu
- En ligne : active GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root). Le jeu sera à `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.
- En local : ouvre `index.html` dans Chrome ou Safari, avec `models.js` et `logo.png` dans le même dossier. Sans internet, il faut aussi `three.min.js` dans ce dossier.

## Jouer hors ligne
Le jeu devient une application qui marche sans internet :
1. Ouvre le jeu une première fois avec internet, sur l'adresse GitHub Pages (https).
2. Le jeu se met en cache tout seul (modèles, logo, Three.js). Ensuite il démarre même en mode avion.
3. Sur téléphone, menu du navigateur > « Ajouter à l'écran d'accueil » pour l'avoir comme une application.

Pour jouer hors ligne en ouvrant `index.html` directement depuis un dossier (sans GitHub Pages), ajoute aussi le fichier `three.min.js` à côté : https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js (ouvre le lien, puis enregistre la page sous le nom `three.min.js`).

## Fichiers
- `index.html` : le jeu (code, interface, portraits).
- `models.js` : les 5 personnages et le pack d'obstacles GLB, en base64 (textures JPEG 2048x2048).
- `logo.png` et `icon-192.png` : logo de l'application.
- `manifest.webmanifest` et `sw.js` : application installable et mode hors ligne.
- `three.min.js` (facultatif) : copie locale de Three.js r128 pour un usage hors ligne sans serveur.
- `.gitignore` : fichiers à ne pas envoyer sur GitHub.

## Dépendance
- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) : fichier local `three.min.js` s'il existe, sinon cdnjs.
