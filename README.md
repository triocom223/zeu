# Jeux mobiles TRIO COMMUNICATION

Prototypes jouables, gratuits au téléchargement, avec achats intégrés et abonnement, en 7 langues (FR, EN, ES, PT, DE, AR, ZH).

| Jeu | Genre | Dossier | Conception |
|---|---|---|---|
| **TRIO LUMIÈRE** ⭐ nouveau | Puzzle de lumière en 3D : miroirs, prisme qui sépare le blanc en rouge-vert-bleu, mélange des couleurs, ville à illuminer | [`trio-lumiere/`](trio-lumiere/index.html) | [`docs/TRIO_LUMIERE_DESIGN.md`](docs/TRIO_LUMIERE_DESIGN.md) |
| TRIO TOWN | Puzzle de circulation par couleur + ville à reconstruire + mini-jeu de saut | [`trio-town/`](trio-town/index.html) | [`docs/RETRO_INGENIERIE.md`](docs/RETRO_INGENIERIE.md) |
| TRIO RUSH | Roguelite « survivor » néon | [`trio-rush/`](trio-rush/index.html) | [`docs/TRIO_RUSH_DESIGN.md`](docs/TRIO_RUSH_DESIGN.md) |
| TRIORBIT | Arcade à une touche sur 3 anneaux | [`index.html`](index.html) | [`docs/GAME_DESIGN.md`](docs/GAME_DESIGN.md) |

## Lancer un jeu

Aucune installation : ouvrez le fichier `index.html` du jeu dans un navigateur, ou servez le dossier :

```bash
npx serve .
# TRIO LUMIÈRE → http://localhost:3000/trio-lumiere/
```

Chaque jeu est une PWA (installable, jouable hors ligne), prête à être emballée avec Capacitor pour Google Play et l'App Store.

> ⚠️ Les paiements et les publicités sont **simulés** (mode démo). Voir `docs/GAME_DESIGN.md` §4 pour les brancher sur RevenueCat et AdMob.
