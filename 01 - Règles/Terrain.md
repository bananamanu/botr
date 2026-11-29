---
projet: "Batailles de la Terre du Milieu"
type: "regles"
phase: "1"
statut: "brouillon-a-tester"
date_maj: "2026-11-29"
tags: [BdTdM, "type/regles", "phase/1", "statut/brouillon"]
version: "0.8"
---

# Batailles de la Terre du Milieu — Règles de terrain

> Ce document définit les règles de terrain de la Phase 1. Il couvre six types de terrain : campagne, terrain boisé, terrain surélevé (colline), cours d'eau, gué, pont et bâtiment. Les terrains fantastiques ou spéciaux propres à certains lieux de la Terre du Milieu sont réservés à une phase ultérieure, si besoin s'en fait sentir.
>
> Ce document est un complément détaillé à [[Regles_Base]] §6 (Mouvement) et §7.5 (Modificateurs de dés liés au terrain), qui donnent déjà la version condensée nécessaire au Playtest #1. Pas de terrain spécifique développé pour le scénario du Pelennor (D017 du [[Document_de_cadrage]]) : le champ de bataille y est majoritairement plat. Ces règles génériques couvrent les éléments ponctuels qu'un scénario pourrait vouloir introduire (bosquet, talus, cours d'eau, ruines).

---

## Table des matières

1. [[#1. Terrain bloquant et terrain impassable]]
2. [[#2. Ligne de vue]]
3. [[#3. Campagne]]
4. [[#4. Terrain boisé]]
5. [[#5. Terrain surélevé]]
6. [[#6. Cours d'eau]]
7. [[#7. Gué]]
8. [[#8. Pont]]
9. [[#9. Bâtiment]]
10. [[#10. Retraites et terrain]]
11. [[#11. Tableau récapitulatif]]

---

## 1. Terrain bloquant et terrain impassable

Deux grandes catégories de terrain ont des effets systémiques sur la ligne de vue et le mouvement.

**Terrain bloquant** : bloque la ligne de vue pour toute unité dont la ligne traverse l'hexagone (sauf exceptions précisées). Les types suivants sont des terrains bloquants : terrain boisé, terrain surélevé, bâtiment.

**Terrain impassable** : aucune unité ne peut entrer dans cet hexagone ni le traverser, que ce soit en mouvement volontaire ou en retraite. Le cours d'eau est impassable, sauf si l'hexagone contient un gué ou un pont.

> 🔗 **Voir aussi** [[Regles_Base]] §6 — Mouvement · §9 — Retraite

---

## 2. Ligne de vue

La **ligne de vue** (LdV) est nécessaire pour toute attaque à distance. Elle est tracée du centre de l'hexagone de l'unité attaquante au centre de l'hexagone de la cible.

La ligne de vue est **bloquée** si elle traverse au moins un hexagone occupé par :

- un **terrain bloquant** (bois, colline, bâtiment), ou
- une **autre unité**, amie ou ennemie.

La ligne de vue **n'est pas bloquée** par :

- l'hexagone de l'unité attaquante elle-même,
- l'hexagone de la cible elle-même,
- la campagne, un cours d'eau, un gué ou un pont.

**Cas d'arête :** lorsque la ligne de vue longe le bord d'un ou plusieurs hexagones, elle est décalée d'un côté. Elle n'est bloquée que s'il y a du terrain bloquant ou une unité des **deux côtés** de la ligne.

**Unités en hauteur (D162) :** une unité positionnée sur un hexagone de terrain surélevé ignore les unités **adjacentes à elle et en contrebas** lorsqu'elle trace sa ligne de vue. Toute autre unité interposée la bloque normalement, de même que le terrain bloquant.

**Le Mûmakil (D138) :** la ligne de vue entre un Mûmakil et n'importe quelle unité est **toujours dégagée, dans les deux sens** — rien ne la bloque, ni les unités interposées, ni le terrain bloquant. La bête dépasse tout ce qui se trouve sur le champ de bataille : elle voit tout, et tout la voit.

**Les unités volantes (D207) :** il en va de même pour toute unité dotée de **[Vol X]** — aujourd'hui le seul Roi-Sorcier sur l'ombre ailée. Sa ligne de vue vers n'importe quelle unité, et celle de n'importe quelle unité vers elle, est **toujours dégagée, dans les deux sens**.

> 🎲 **Tranché au Playtest #5 (D138).** Le ruling s'était imposé de lui-même à la table — personne ne se demande sérieusement si un oliphant est caché derrière une ligne d'orques. Il est écrit ici parce qu'un joueur de convention, lui, posera la question.

> 🔄 **Point clos (D207).** Renvoyé en « Phase 2 » depuis juillet, il est réglé : une unité volante voit et est vue comme le Mûmakil. Le seul autre cas de vue hors norme du jeu.

> 🔗 **Voir aussi** [[Regles_Base]] §7.4 — Ligne de vue

---

## 3. Campagne

La **campagne** désigne tout hexagone de terrain ouvert, sans obstacle ni élévation. C'est le terrain de référence du jeu.

| Aspect | Règle |
|---|---|
| **Mouvement** | Aucune restriction. |
| **Combat** | Aucune restriction. |
| **Ligne de vue** | Dégagée. |
| **Retraite** | Aucune restriction. |

_Tout ce qui n'est pas qualifié autrement est de la campagne._

---

## 4. Terrain boisé

Le **terrain boisé** représente les bois, bosquets et sous-bois de la Terre du Milieu. Ces zones offrent un couvert naturel mais gênent les manœuvres et les tirs.

> 🎲 **Note de design** Certaines unités pourront à l'avenir porter la règle [Terrain favori : Boisé] (voir [[Regles_Speciales]]), qui annule toutes les restrictions de mouvement et de combat du terrain boisé pour elles — la LdV du bois reste bloquante même pour ces unités. Aucun peuple de la V1 ne porte cette règle pour l'instant.

### 4.1 Mouvement

Une unité qui **entre** dans un hexagone de terrain boisé **s'y arrête immédiatement**, quelle que soit sa valeur de mouvement restante.

- Une unité déjà en forêt en début de tour peut la quitter normalement en dépensant 1 point de mouvement, puis continuer son déplacement.

### 4.2 Combat

- Toute attaque dont **l'attaquant ou la cible** se trouve en terrain boisé est limitée à **2 dés maximum** (avant modificateurs : les bonus de carte, de badge ou de colline s'ajoutent ensuite, puis le plafond absolu de 6 — D160).
- Cette limite s'applique aussi bien au **tir** qu'à la **mêlée**.
- Si la valeur d'attaque de l'unité est inférieure ou égale à 2, elle lance ses dés normalement.

> 💡 **Exemple de jeu**
> Une unité d'Infanterie (4 dés) attaque une unité positionnée dans un bois : 2 dés au lieu de 4.

### 4.3 Ligne de vue

Un hexagone de terrain boisé est du **terrain bloquant** : il bloque la LdV pour toute unité extérieure dont la ligne le traverse. Une unité dans le bois trace sa LdV normalement vers l'extérieur.

---

## 5. Terrain surélevé

Le **terrain surélevé** représente les collines et promontoires qui offrent un avantage tactique décisif.

### 5.1 Mouvement

Le terrain surélevé **n'impose aucune restriction de mouvement**.

### 5.2 Combat

Une unité qui attaque **depuis** un hexagone de terrain surélevé vers un hexagone en **contrebas** gagne **+1 dé** (mêlée et tir).

Ce bonus ne s'applique **pas** si :
- l'attaquant et la cible sont tous les deux en hauteur (même altitude),
- l'attaquant est en contrebas et la cible est en hauteur.

> 💡 **Exemple de jeu**
> Des archers (2 dés) en hauteur tirent sur une unité en contrebas : 3 dés. Une unité en contrebas attaque une unité en hauteur : 0 bonus.

### 5.3 Ligne de vue

- Un hexagone de terrain surélevé est du **terrain bloquant** pour les unités en contrebas.
- Une unité en hauteur ignore les unités adjacentes en contrebas pour tracer sa LdV (D162) — ni les autres unités, ni le terrain bloquant.

---

## 6. Cours d'eau

Le **cours d'eau** représente rivières, lacs et étendues d'eau infranchissables.

### 6.1 Mouvement

Un hexagone de cours d'eau est **impassable** : aucune unité ne peut y entrer ni le traverser, sauf si l'hexagone contient un gué ou un pont.

### 6.2 Combat

Non applicable — aucune unité ne peut occuper un hexagone de cours d'eau.

### 6.3 Ligne de vue

Un hexagone de cours d'eau **ne bloque pas la ligne de vue**.

> 🔄 **Point clos (D186).** La traversée par une unité volante est réglée par [Vol X] (livret de référence) : elle survole unités et terrain, cours d'eau compris, et termine son vol hors cours d'eau.

---

## 7. Gué

Un **gué** est un point de passage praticable à travers un cours d'eau.

### 7.1 Mouvement

Une unité qui **entre** dans un hexagone de gué **s'y arrête immédiatement**, quelle que soit sa valeur de mouvement restante. Elle peut quitter le gué normalement au tour suivant.

### 7.2 Combat

- Toute unité **positionnée dans un gué** attaque avec un maximum de **2 dés** (avant modificateurs, D160), en mêlée comme au tir.
- Cette limite s'applique à l'**attaquant uniquement**. Une unité sur la berge attaquant une unité dans le gué utilise sa valeur d'attaque normale.

> 💡 **Exemple de jeu**
> Une unité dans un gué riposte avec 3 dés en profil : 2 dés au lieu de 3. Une unité sur la berge l'attaque normalement.

### 7.3 Ligne de vue

Un hexagone de gué **ne bloque pas la ligne de vue**.

---

## 8. Pont

Le **pont** est un ouvrage franchissant un cours d'eau.

### 8.1 Mouvement

Un pont **n'impose aucune restriction de mouvement**. Les règles d'occupation standard s'appliquent : une seule unité peut occuper l'hexagone de pont à la fois.

### 8.2 Combat

Aucune règle spéciale. Les unités sur un pont combattent normalement.

### 8.3 Ligne de vue

Un hexagone de pont **ne bloque pas la ligne de vue**.

---

## 9. Bâtiment

Le **bâtiment** représente les constructions de la Terre du Milieu : ruines, fermes, bastions, fortifications.

### 9.1 Mouvement

Une unité qui **entre** dans un hexagone de bâtiment **s'y arrête immédiatement**. Elle peut combattre normalement depuis le bâtiment ce tour, et le quitter normalement au tour suivant.

### 9.2 Combat — [Protection X]

Une unité occupant un bâtiment bénéficie de **[Protection]** : elle ignore **1 touche** par attaque, quel que soit le type de bâtiment (D193). *Barème d'origine, supprimé par D193 :*

| Type de bâtiment | [Protection X] |
|---|---|
| **Ruine** | [Protection 1] |
| **Bâtiment solide** | [Protection 2] |
| **Fortification** | [Protection 3] |

**Effet :** l'unité ignore 1 touche par attaque reçue, avant le jet d'[Armure] et avant d'appliquer les pertes (D164). S'applique à toutes les attaques (mêlée et tir).

> 💡 **Exemple de jeu**
> Une unité dans un bâtiment [Protection] reçoit 5 touches et 1 Drapeau : elle ignore 1 touche → 4 touches effectives. Le Drapeau force 1 hexagone de retraite.

### 9.3 Ligne de vue

Un hexagone de bâtiment est du **terrain bloquant** : il bloque la LdV pour toute unité extérieure. Une unité à l'intérieur trace sa LdV normalement vers l'extérieur.

---

## 10. Retraites et terrain

**Règle générale :**

Le terrain **n'a aucun effet** sur la retraite. Une unité en retraite traverse librement la forêt, le gué, le bâtiment et le terrain surélevé sans s'arrêter.

Seules deux situations **bloquent** la retraite et infligent **1 touche par hexagone non résolu** :

- **Terrain impassable** (cours d'eau, bord du plateau)
- **Unité, amie ou ennemie,** sur le chemin de retraite (le soutien par une unité amie est abandonné, D169)

| Obstacle rencontré en retraite | Effet |
|---|---|
| **Campagne, forêt, gué, bâtiment, terrain surélevé, pont** | Aucun — retraite continue normalement. |
| **Cours d'eau / bord du plateau** | Bloqué — 1 touche par hexagone non résolu. |
| **Unité amie ou ennemie** | Bloqué — 1 touche par hexagone non résolu. |

> 🔗 **Voir aussi** [[Regles_Base]] §9 — Retraite

---

## 11. Tableau récapitulatif

| Terrain | Mouvement | Combat (attaquant) | Combat (cible) | Ligne de vue | Retraite |
|---|---|---|---|---|---|
| **Campagne** | Libre | Normal | Normal | Dégagée | Libre |
| **Terrain boisé** | Arrêt à l'entrée | Max 2 dés | Max 2 dés | Bloquante si traversée | Libre |
| **Terrain surélevé** | Libre | +1 dé si cible en contrebas | Normal | Bloquante (unités en hauteur ignorent les unités adjacentes en contrebas) | Libre |
| **Cours d'eau** | Impassable | — | — | Dégagée | **Impassable** |
| **Gué** | Arrêt à l'entrée | Max 2 dés si dans le gué | Normal | Dégagée | Libre |
| **Pont** | Libre (1 unité max) | Normal | Normal | Dégagée | Libre |
| **Bâtiment** | Arrêt à l'entrée | Normal | Normal + [Protection] | Bloquante si traversée | Libre |

> **Note sur [Terrain favori : X] :** une unité portant cette règle pour un type de terrain donné ignore le plafond de dés et l'arrêt à l'entrée pour ce terrain. La ligne de vue du terrain s'applique normalement à toutes les unités, y compris celles-ci. Aucun peuple de la V1 ne porte cette règle pour l'instant (voir [[Regles_Speciales]]).

> **Note sur [Protection] :** 1 touche ignorée par attaque, quel que soit le bâtiment (D193). S'applique aux touches en combat uniquement.

---

> 🔗 **Voir aussi**
> [[Regles_Base]] — [[Regles_Speciales]] — [[Document_de_cadrage]]

---

*Version : 0.8 — Phase 1 — 2026-11-29. **D207** : la ligne de vue d'une unité dotée de [Vol X] est toujours dégagée, dans les deux sens, comme celle du Mûmakil (§2). Les deux points ouverts « Phase 2 » sur le vol sont clos, la traversée étant déjà réglée par [Vol X] (D186).*

*Version : 0.7 — Phase 1 — 2026-10-17. **D193** : [Protection X] devient [Protection], 1 touche ignorée par attaque quel que soit le bâtiment (§9.2, §11). Le barème ruine/solide/fortification reste affiché sous la règle, pour l'historique.*

*Version : 0.6 — Phase 1 — 2026-09-30. **P14a.5.** **D164** : [Protection X] s'applique avant le jet d'[Armure] (§9.2). **D169** : soutien abandonné, une unité amie bloque la retraite comme une unité ennemie (§10).*

*Version : 0.5 — Phase 1 — 2026-09-28. **P14a.4.** **D160** : « avant modificateurs » confirmé et explicité pour le bois et le gué (§4.2, §7.2). **D161** : le gué ne plafonne que l'attaquant qui s'y trouve (§7.2 inchangé, [[Regles_Base]] §7.5 aligné). **D162** : une unité en hauteur n'ignore plus que les unités adjacentes en contrebas pour tracer sa ligne de vue (§2, §5.3, §11) — à reprendre à l'entrée *Colline* du livret de référence.*

*Version : 0.4 — Phase 1 — 2026-09-27. **D158 — la contre-attaque de combat devient la riposte**, sans changement de mécanique (« riposter », « subir une riposte »). La carte de commandement *Contre-attaque* garde son nom.*

*Version : 0.3 — Phase 1 — 2026-09-19. **P13 — D138, exception de ligne de vue du Mûmakil.** §2 : la LdV entre un Mûmakil et n'importe quelle unité est toujours dégagée dans les deux sens, unités interposées et terrain bloquant compris. Seule exception de ce type dans le jeu. Aucune autre règle de terrain touchée.*

*Version : 0.2 — Phase 1 — 2026-08-16. **Corrections de relecture — revue de finalisation « Verrouillage v1.0 ».** Liens `[[Document de cadrage]]` corrigés en `[[Document_de_cadrage]]` (nom réel du fichier, 2 occurrences). Aucune décision mécanique — pas de numéro D.*

*Version : 0.1 — Phase 1 — 2026-07-19.*
*Première adaptation de Batailles de la Terre du Milieu (BdTdM) : reprise du corps de règles générique (campagne, bois, colline, cours d'eau, gué, pont, bâtiment), sans reprise du contenu spécifique à l'autre projet dont il est issu. Retrait des exemples et références liés à cet autre univers, des notes de changelog propres à son historique de phases, et de toute mention de faction. Renommé depuis `BdVM_Terrain.md`.*
