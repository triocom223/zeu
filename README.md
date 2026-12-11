# TRIORBIT — un jeu TRIO COMMUNICATION

Jeu d'arcade mobile : une bille tourne sur **3 anneaux**. Touchez à **gauche** pour l'anneau intérieur et à **droite** pour l'extérieur. Évitez les barrières, ramassez les gemmes. Chaque niveau va plus vite et ajoute de nouveaux obstacles.

- 🎮 Niveaux infinis à difficulté progressive (barrières fixes, oscillantes, clignotantes, longues)
- 🌍 7 langues : FR, EN, ES, PT, DE, AR (de droite à gauche), ZH, détectées automatiquement
- 💎 Gratuit avec boutique (apparences, boucliers, packs de gemmes, suppression des pubs)
- 👑 Premium : 2,99 €/mois ou 19,99 €/an (−44 %)
- 🎁 Récompense quotidienne sur 7 jours, 5 vies rechargeables, combos, « Frôlé ! »
- 📱 PWA installable et jouable hors ligne, prête à être emballée avec Capacitor

## Lancer le jeu

Aucune installation : ouvrez `index.html` dans un navigateur, ou servez le dossier :

```bash
npx serve .
```

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | Tout le jeu (moteur, rendu, interface, traductions, boutique) |
| `manifest.webmanifest`, `sw.js`, `icon.svg` | Installation sur l'écran d'accueil et jeu hors ligne |
| `docs/GAME_DESIGN.md` | Analyse des jeux à succès, conception, économie, feuille de route |

> ⚠️ Les paiements et les publicités sont **simulés** (mode démo). Voir `docs/GAME_DESIGN.md` §4 pour les brancher sur RevenueCat (Google Play / App Store) et AdMob.
