# TRIO LUMIÈRE : document de conception

**Genre :** puzzle de lumière en 3D, joué à une seule main.
**Promesse :** « Guidez la lumière, mélangez les couleurs, illuminez la ville. »
**Pourquoi c'est original :** aucun des jeux étudiés (Bus Fever, Foodstars, Kingshot, Doodle Jump, Bounce) ne repose sur la lumière et le mélange des couleurs. Le thème illustre directement le nom de la marque : le **TRIO** rouge, vert et bleu forme la lumière blanche.

## 1. Règles

| Élément | Rôle |
|---|---|
| ☀️ **Source** | Émet un rayon blanc (ou coloré dans les niveaux avancés) |
| 🪞 **Miroir** | Se tourne d'un toucher et dévie le rayon à 90° |
| 🪨 **Miroir de pierre** | Ne tourne pas : il faut faire avec |
| 🔺 **Prisme** | Sépare le blanc en TRIO : rouge à gauche, vert tout droit, bleu à droite |
| 🏮 **Lanterne** | Veut **exactement** une couleur : rouge + vert = jaune, vert + bleu = cyan, rouge + bleu = magenta, les trois = blanc |
| 💎 **Cristal coloré** | Ne laisse passer que sa couleur |
| 🌳 Rocher, arbre, cristal | Bloquent la lumière |

- **Victoire :** toutes les lanternes brillent de la bonne couleur.
- **Énergie ⚡ :** chaque toucher coûte 1. À 0, le niveau est perdu. On peut alors ajouter 5 touches (100 pièces ou une pub) ou abandonner (−1 vie).
- **Étoiles :** 3 ⭐ si on résout en un nombre de touches inférieur ou égal au « par » du niveau, 2 ⭐ jusqu'à par + 2, sinon 1 ⭐.

## 2. Progression de la difficulté

| Niveau | Nouveauté |
|---|---|
| 1–2 | Plateau 4×5, une main montre où toucher |
| 3 | Le prisme et les lanternes colorées |
| 6 | Le mélange des couleurs (jaune, cyan, magenta) |
| 7 | Obstacles |
| 9 | Miroirs de pierre |
| 10, 20, 30… | Niveau **difficile** 🔥 : moins d'énergie, double récompense |
| 12 | Cristaux colorés |
| 15 | Deux sources de lumière |
| 25 et plus | Plateau 7×9, jusqu'à 15 miroirs, pièges hors du chemin |

Les niveaux sont **générés à l'infini**. Pour chaque niveau, le jeu construit d'abord une solution, puis dérègle les miroirs : **une solution existe toujours**. Ceci a été vérifié automatiquement sur les niveaux 1 à 300.

## 3. Rétention

- **Ville Lumière :** chaque niveau réussi allume une maison de l'île de nuit, avec une animation à l'accueil. 20 niveaux complètent un quartier, ce qui rapporte 1 000 pièces + 3 💡 + 3 ⚡ et fait passer à l'île suivante. Il y a 5 îles, et elles se répètent ensuite.
- **Lumo**, la luciole mascotte, vole autour de la tour TRIO.
- Cadeau du jour sur 7 jours, vies qui se rechargent (une toutes les 30 min), tirelire.

## 4. Ce qu'on peut vendre (prix démo en EUR, localisés par les stores)

| Produit | Prix | Contenu |
|---|---|---|
| Pack de bienvenue | 0,99 € (une fois) | 1 000 🪙 + 3 💡 + 3 ⚡ + 2 h de vies illimitées |
| Offre du jour | 1,99 € | 2 500 🪙 + 5 💡 |
| Pièces | 0,99 / 2,99 / 5,99 / 12,99 € | 1 000 / 3 500 / 8 000 / 20 000 🪙 |
| Tirelire | 2,99 € | Jusqu'à 2 000 🪙 accumulées en jouant |
| Supprimer les pubs | 3,99 € | Définitif |
| **Thèmes** (objets cosmétiques) | Aurore 800 🪙 · Néon 1 500 🪙 · Sakura 1,99 € · Or royal (Club) | Change le ciel, le plateau et l'ambiance |
| **Club Lumière** | **2,99 €/mois** ou **17,99 €/an (−50 %)**, 3 jours d'essai | Zéro pub, vies illimitées, 3 indices par jour, tirelire ×2, thème Or royal |
| Indice 💡 ×3 / Énergie ⚡ ×3 | 300 🪙 / 180 🪙 | |
| Continuer | 100 🪙 ou une pub | +5 touches |

**Publicités :** les pubs récompensées sont volontaires (doubler le gain, continuer). Les interstitielles ne s'affichent qu'à partir du niveau 9, une fois toutes les 3 victoires, et jamais pour les payeurs.

> ⚠️ Les paiements et les pubs sont **simulés**. Pour la production : RevenueCat (abonnements et achats), AdMob (publicités) et Firebase (statistiques et réglages à distance) ; voir `GAME_DESIGN.md` §4.

## 5. Technique

- Un seul fichier `index.html` + **Three.js r160** (`vendor/three.min.js`, licence MIT), sans serveur.
- Rendu 3D : ombres douces, tonalité ACES, rayons lumineux additifs avec photons animés, particules.
- 7 langues (FR, EN, ES, PT, DE, AR en écriture de droite à gauche, ZH).
- PWA installable et jouable hors ligne. Prête pour Capacitor (Android et iOS).
- Fonctions de test exposées dans `window.__lum`.
