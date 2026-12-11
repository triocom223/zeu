# Jeux mobiles TRIO COMMUNICATION

Deux prototypes jouables, gratuits avec achats intégrés et abonnement Premium, en 7 langues (FR, EN, ES, PT, DE, AR, ZH).

| Jeu | Genre | Dossier | Conception |
|---|---|---|---|
| **TRIO RUSH** ⭐ | Roguelite « survivor » néon : on bouge avec le pouce, le héros tire seul, on choisit 1 bonus sur 3, un boss à chaque étape | [`trio-rush/`](trio-rush/index.html) | [`docs/TRIO_RUSH_DESIGN.md`](docs/TRIO_RUSH_DESIGN.md) |
| **TRIORBIT** | Arcade à une touche sur 3 anneaux, niveaux de plus en plus rapides | [`index.html`](index.html) | [`docs/GAME_DESIGN.md`](docs/GAME_DESIGN.md) |

## Lancer un jeu

Aucune installation : ouvrez le fichier `index.html` du jeu dans un navigateur, ou servez le dossier :

```bash
npx serve .
# TRIORBIT  → http://localhost:3000/
# TRIO RUSH → http://localhost:3000/trio-rush/
```

Chaque jeu est une PWA : installable sur l'écran d'accueil, jouable hors ligne et prête à être emballée avec Capacitor pour Google Play et l'App Store.

> ⚠️ Les paiements et les publicités sont **simulés** (mode démo). Voir `docs/GAME_DESIGN.md` §4 pour les brancher sur RevenueCat et AdMob.
