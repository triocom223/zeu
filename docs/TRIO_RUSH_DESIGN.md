# TRIO RUSH — Dossier de conception

**Éditeur :** TRIO COMMUNICATION · **Genre :** roguelite « survivor » / auto-shooter (hybrid-casual) · **Plateformes :** Android, iOS, Web (PWA)
**Langues :** français, anglais, espagnol, portugais, allemand, arabe (droite à gauche), chinois simplifié

---

## 1. Pourquoi ce genre

Les jeux « survivor » sont parmi les genres mobiles qui ont le plus progressé ces dernières années : **Vampire Survivors**, **Survivor.io**, **Archero**, **Brotato**, **Magic Survival**. Ils combinent ce qui marche le mieux aujourd'hui :

| Ressort | Comment TRIO RUSH l'utilise |
|---|---|
| **Une seule main, zéro apprentissage** | On glisse le pouce n'importe où pour bouger, le héros tire tout seul |
| **Montée en puissance visible** | On commence avec 1 tir, on finit avec des lames, des éclairs et des ondes de choc qui nettoient l'écran |
| **Un choix toutes les 15–20 secondes** | « Choisissez 1 sur 3 », le clin d'œil au nom **TRIO**. Chaque partie donne un équipement différent, donc on a toujours envie de rejouer |
| **Récompense variable** | Cartes rares (bleues, +20 ❤️) et épiques (violettes, bonus appliqué deux fois) au hasard |
| **Un objectif clair et court** | Survivre 75 secondes, puis vaincre le boss. Une partie complète dure 1 min 30 à 2 min |
| **Moment spectaculaire à déclencher soi-même** | Le bouton **ULTIME** se charge avec les éliminations et vide l'écran |
| **Progression permanente** | Pièces → héros et améliorations définitives (Puissance, Vie, Fortune) |

### Différences avec TRIORBIT

| | TRIORBIT | TRIO RUSH |
|---|---|---|
| Commande | 2 zones de toucher | joystick libre + 1 bouton ultime |
| Profondeur | réflexes | réflexes + stratégie (combinaisons de bonus) |
| Rejouabilité | niveaux de plus en plus rapides | chaque partie est différente (12 bonus, 3 héros) |
| Spectacle | sobre | explosions, chiffres de dégâts, boss, flash |
| Rentabilité attendue | modérée (pubs) | plus forte (héros, pack de démarrage, abonnement) |

---

## 2. Contenu de la version 1

**3 héros.** Ils forment le « trio ».
- **Volt** (cyan, gratuit) : équilibré, commence avec l'éclair en chaîne
- **Blaze** (magenta, 1 500 🪙 ou pack de démarrage) : +30 % de dégâts, double tir, −20 % de vie
- **Nova** (jaune, 4 000 🪙 ou incluse dans Premium) : +20 % de vitesse, 2 lames orbitales, aimant +30 %

**12 bonus en cours de partie :** Puissance, Cadence, Tir multiple, Perforation, Vitesse, Vie max, Lames orbitales, Éclair en chaîne, Aimant, Critique, Onde de choc, Régénération.

**6 types d'ennemis**, chacun avec sa forme, sa couleur et des yeux qui suivent le joueur :

| Ennemi | Forme | Comportement | Apparaît |
|---|---|---|---|
| Grunt | rond rouge | fonce sur le joueur | dès le début |
| Runner | triangle orange | rapide et fragile | dès 10 s, ou étape 2 |
| Tank | carré violet | lent et résistant | dès 28 s, ou étape 3 |
| Shooter | pentagone vert | garde ses distances et tire | étape 2 |
| Splitter | hexagone rose | se divise en 2 runners | étape 3 |
| **Boss** | octogone rouge géant | salves circulaires et charges | à 75 s |

Des vagues d'encerclement arrivent à 20, 40 et 60 secondes.

### Courbe de difficulté
- Vie des ennemis : `× (1 + 0,45 × (étape − 1)) × (1 + 0,7 × temps/75 s)`
- Apparitions : `(1,5 + 0,04 × t) × (1 + 0,22 × (étape − 1))` ennemis par seconde
- Boss : `900 × (1 + 0,6 × (étape − 1))` PV, avec des salves plus fréquentes à chaque étape
- Niveaux : XP nécessaire `3 + 2n + 0,15n²`, pour un premier choix de bonus en moins de 10 secondes

---

## 3. Modèle économique

| Source | Détail | Prix indicatif |
|---|---|---|
| Pub récompensée (volontaire) | revivre une fois par partie | — |
| Pub interstitielle | une toutes les 3 parties, jamais pendant le jeu | — |
| **Pack de démarrage** (une seule fois) | héros Blaze + 2 000 🪙 | 1,99 € |
| Packs de pièces | 1 000 / 3 000 (+20 %) / 10 000 (meilleure offre) | 0,99 / 2,49 / 6,99 € |
| Supprimer les pubs | définitif | 2,99 € |
| **Premium mensuel** | énergie illimitée, zéro pub, pièces ×2, Nova, 1 résurrection gratuite par partie | 3,99 € / mois |
| **Premium annuel** (mis en avant) | mêmes avantages, 7 jours d'essai | 23,99 € / an (≈ 2,00 €/mois, **−50 %**) |

L'énergie (5 parties, une recharge toutes les 15 min) limite le temps de jeu gratuit sans le bloquer : 200 🪙 permettent de la recharger.

> Tous les paiements et publicités sont **simulés** dans ce prototype. Pour la mise en production (Capacitor, RevenueCat, AdMob, Firebase), voir la feuille de route de `GAME_DESIGN.md` §4. Elle s'applique telle quelle à TRIO RUSH.

---

## 4. Prochaines idées (pour fidéliser sur la durée)
- **Pass de saison** mensuel (piste gratuite + piste Premium) avec apparences de héros
- **Armes évoluées** : deux bonus au maximum fusionnent en une super-arme (par ex. Lames + Éclair = « Tempête »)
- **Chapitres à thème** (désert, ville néon, océan) avec des boss uniques
- **Mode infini** avec classement mondial et défi du jour
- **Événements culturels** (Ramadan, CAN, Coupe du monde, Noël) avec héros limités
- **Coffres d'équipement** gagnés en jouant (arme, armure, anneau), comme dans Archero
