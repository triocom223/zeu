# TRIORBIT — Dossier de conception

**Éditeur :** TRIO COMMUNICATION · **Genre :** arcade « hyper-casual / hybrid-casual » · **Plateformes :** Android, iOS, Web (PWA)
**Langues (v1) :** français, anglais, espagnol, portugais, allemand, arabe (lecture de droite à gauche), chinois simplifié

---

## 1. Ce que font les jeux mobiles les plus téléchargés

Cette analyse s'appuie sur les jeux qui dominent les classements de téléchargement depuis plusieurs années. Les chiffres sont des ordres de grandeur publics, pas des données vérifiées pour ce projet.

| Jeu | Mécanique | Ce qui attire et retient les joueurs | Revenus |
|---|---|---|---|
| **Subway Surfers** | Course infinie, 3 couloirs, glisser pour changer | 3 couloirs = lecture instantanée, montée de la vitesse, personnages et planches à collectionner, événements hebdomadaires | Pubs vidéo (continuer), achats de pièces et de clés |
| **Candy Crush Saga** | Puzzle par niveaux | Des milliers de niveaux courts, une difficulté en dents de scie, un système de vies (5 vies, recharge en temps réel), des bonus | Vies, coups supplémentaires, bonus, abonnement |
| **Block Blast / Royal Match** | Puzzle simple et « satisfaisant » | Parties de 1 à 3 minutes, retour visuel et sonore très fort, progression visible | Pubs + achats de pièces, Pass de saison |
| **Stack, Helix Jump, Color Switch** (style Voodoo / Ketchapp) | Une seule touche | Compris en 1 seconde, « encore une partie », record à battre | Presque tout en pubs, avec option « sans pub » |
| **Crossy Road** | Arcade infinie | Plus de 100 personnages à collectionner, cadeau gratuit régulier | Personnages payants, pubs récompensées volontaires |
| **Clash Royale / Brawl Stars** | Compétitif | Coffres, récompenses quotidiennes, Pass mensuel | Pass mensuel, gemmes |

### Les ressorts communs à reprendre

1. **Compris en moins de 3 secondes.** Une ou deux commandes, pas de tutoriel long.
2. **Des parties courtes** (30 s à 2 min) qui se jouent dans le bus ou une file d'attente.
3. **Une difficulté progressive et lisible.** Vitesse et densité augmentent, et un nouvel obstacle apparaît régulièrement pour garder l'effet de surprise.
4. **« Juice ».** Particules, sons, vibrations, tremblement d'écran, combos et messages « Presque ! » qui donnent envie de rejouer.
5. **Des raisons de revenir chaque jour.** Récompense quotidienne avec série, vies qui se rechargent, événements.
6. **Collection et personnalisation.** Apparences (skins) qu'on gagne ou qu'on achète.
7. **Un modèle hybride.** Pubs récompensées *volontaires* (continuer, doubler) + petits achats + abonnement qui retire les frictions.
8. **Ne jamais bloquer le joueur gratuit.** Les joueurs gratuits peuvent tout faire en jouant. L'argent sert à aller plus vite ou plus loin, pas à débloquer le jeu.

---

## 2. Le concept : TRIORBIT

> Une bille tourne autour de **trois anneaux**, un clin d'œil au nom **TRIO**. Touchez **à gauche** pour passer sur l'anneau intérieur et **à droite** pour l'anneau extérieur. Évitez les barrières, ramassez les gemmes et terminez le niveau.

- **Originalité :** Subway Surfers lit 3 couloirs en ligne droite. Ici, les 3 couloirs sont circulaires et on voit les obstacles arriver sur les trois quarts du cercle, ce qui demande de prévoir son trajet.
- **Identité de marque :** 3 anneaux aux 3 couleurs (cyan, magenta, jaune), signature « un jeu TRIO COMMUNICATION » sur l'écran d'accueil.
- **Commandes :** deux zones de toucher (gauche et droite). Les flèches du clavier marchent sur ordinateur.

### Boucle de jeu (core loop)

```
Jouer un niveau (30–90 s) → ramasser N gemmes → niveau suivant (plus rapide)
         ↓ échec                                   ↓
  Continuer (gemmes / pub) ou perdre 1 vie     Gemmes → boutique (apparences, boucliers)
```

### Progression de la difficulté (`diff()` dans `index.html`)

| Paramètre | Niveau 1 | Niveau 10 | Niveau 25 | Formule |
|---|---|---|---|---|
| Vitesse | 1,4 rad/s | 2,2 rad/s | 3,4 rad/s | `1,3 + 0,085 × niveau` (max 3,6) |
| Gemmes à ramasser | 7 | 21 | 43 | `6 + 1,5 × niveau` |
| Vagues à 2 anneaux bloqués | 0 % | 45 % | 55 % | `−0,05 + 0,05 × niveau` (max 55 %) |
| Temps de réaction minimum | — | ≥ 0,40 s | ≥ 0,40 s | garde-fou : le jeu reste toujours faisable |

**Nouveaux obstacles introduits progressivement :**
- Niveau 1 : barrière fixe (rouge)
- Niveau 3 : barrière **oscillante** (rose) qui glisse d'avant en arrière
- Niveau 6 : barrière **clignotante** (orange), active 60 % du temps
- Niveau 9 : barrière **longue**

**Règle d'équité :** une vague ne bloque jamais les 3 anneaux. Il reste toujours un passage.

### Éléments de « juice » et de rétention déjà en place

- Combo de gemmes ×2 à ×5 ; bonus « Frôlé ! » quand on change d'anneau juste avant une barrière
- Particules, tremblement d'écran, sons synthétisés, vibrations (désactivables)
- Récompense quotidienne sur 7 jours (de 20 à 300 gemmes, plus un bouclier le 7ᵉ jour)
- 5 vies, une vie rechargée toutes les 15 min
- Record de score, nouveau record mis en avant

---

## 3. Modèle économique (free-to-play hybride)

### Gratuit
- Tout le jeu est jouable gratuitement ; les gemmes se gagnent en jouant.
- Pub interstitielle limitée à **une toutes les 4 parties** (jamais pendant une partie).
- Pub **récompensée et volontaire** pour continuer après un échec, une fois par partie.

### Petits achats (in-app)
| Produit | Prix indicatif | Identifiant store |
|---|---|---|
| 500 gemmes | 0,99 € | `gems_500` |
| 1 500 gemmes (+20 %) | 2,49 € | `gems_1500` |
| 5 000 gemmes (meilleure offre) | 6,99 € | `gems_5000` |
| Supprimer les pubs (définitif) | 2,99 € | `remove_ads` |

Avec les gemmes, on achète des apparences (250 à 1 200), des boucliers (150), un « continuer » (50) ou une recharge de vies (100).

### Abonnement TRIORBIT Premium
| Formule | Prix | Équivalent mensuel |
|---|---|---|
| Mensuel | 2,99 € / mois | 2,99 € |
| **Annuel** (mis en avant) | **19,99 € / an** | **1,67 € → −44 %** |

Avantages : vies illimitées, zéro publicité, **gemmes ×2**, apparences exclusives Or et Galaxie. L'offre annuelle comprend un essai gratuit de 7 jours.

> Les prix sont donnés en euros pour la démo. Google Play et l'App Store convertissent automatiquement en monnaie locale (FCFA, $, R$, etc.) et permettent des prix adaptés à chaque pays, ce qui est important pour un lancement international, en Afrique notamment.

---

## 4. Passage en production (feuille de route)

| Étape | Outil recommandé | État |
|---|---|---|
| Prototype jouable, 7 langues, boutique et Premium simulés | HTML5 Canvas, aucune dépendance | ✅ fait |
| Emballage en application Android / iOS | **Capacitor** (`npx cap add android` / `ios`) | à faire |
| Achats et abonnements réels | **RevenueCat** (gère Google Play Billing et StoreKit, essais et remises) | à faire. Remplacer `pay()` dans `index.html` |
| Publicités | **Google AdMob** (récompensées + interstitielles), consentement RGPD/UMP | à faire. Remplacer `showAd()` |
| Statistiques et réglage de la difficulté | Firebase Analytics + Remote Config (régler `diff()` sans mise à jour) | à faire |
| Classements et succès | Google Play Games / Game Center | à faire |
| Sauvegarde dans le cloud | Firebase Auth anonyme + Firestore | à faire |
| Publication | Fiches store dans les 7 langues, captures, politique de confidentialité | à faire |

### Indicateurs à suivre après le lancement
- Rétention J1 / J7 / J30 (objectifs hyper-casual : ~40 % / 15 % / 5 %)
- Niveau où les joueurs abandonnent (pour ajuster la courbe de difficulté)
- Taux de conversion vers Premium, part de l'annuel
- ARPDAU (revenu moyen par joueur actif et par jour), regards de pubs par joueur

### Idées pour les versions suivantes
- Défi du jour (même niveau pour tous, classement mondial)
- Événements saisonniers (Ramadan, Noël, CAN, Coupe du monde) avec apparences limitées
- Pass de saison mensuel (piste gratuite + piste Premium)
- Mode « infini » pour la chasse au record
- Nouveaux obstacles : portails, anneaux qui s'inversent, gemmes mobiles
