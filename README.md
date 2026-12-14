# Triathlon Congo

<img src="logo.png" alt="Logo Triathlon Congo" width="120">

Jeu de course 3D en WebGL (Three.js r128) : nage, moto et course à pied à travers la RDC.
Quentin Remacle doit sauver Quentiana. Personnages et obstacles en GLB réalistes, textures HD, zèbres, boutique avec essayage 3D, histoire en scènes 3D et réglage de qualité (Normale, Haute, Ultra).

## Lancer le jeu
- En ligne : active GitHub Pages (Settings > Pages > Deploy from a branch > `main` / root). Le jeu sera à `https://TON-PSEUDO.github.io/NOM-DU-DEPOT/`.
- En local : ouvre `index.html` dans Chrome ou Safari, avec `models.js` et `logo.png` dans le même dossier (internet requis pour charger Three.js).

## Fichiers
- `index.html` : le jeu (code, interface, portraits).
- `models.js` : les 5 personnages et le pack d'obstacles GLB, en base64 (textures JPEG 2048x2048).
- `logo.png` : logo de l'application (512x512).
- `.gitignore` : fichiers à ne pas envoyer sur GitHub.

## Dépendance
- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js), chargé depuis cdnjs.
