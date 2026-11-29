---
projet: "Batailles de la Terre du Milieu"
type: "regles"
phase: "1"
statut: "brouillon-a-tester"
date_maj: "2026-11-29"
tags: [BdTdM, "type/regles", "phase/1", "statut/brouillon"]
version: "0.45"
---

# Batailles de la Terre du Milieu — Règles spéciales

> **Objet de ce document (refonte P2, D062).** Depuis le pivot « taxonomie visuelle » (D059–D061), l'identité d'une unité — **classe** (couleur du jeton = dés), **type** (plateau/socle), **mode** (symbole du jeton, mêlée/distance — jeton unique depuis D089) — se lit d'un coup d'œil, et l'essentiel des règles en **découle** au lieu d'être mémorisé profil par profil. Ce glossaire n'est donc plus un catalogue : c'est la **référence des signatures**, la courte liste des capacités marquantes qu'un adversaire doit pouvoir identifier **d'un coup d'œil**. Il conserve en tête le **socle générique** (vocabulaire défensif/offensif universel), renvoie à [[Regles_Base]] pour tout ce qui est intrinsèque à la taxonomie, et liste en fin de document ce qui a été retiré.
>
> Aligné sur **[[Regles_Base]] v0.6** et **[[Terrain]]**. Les règles universelles (Faible, riposte, avance, retraite, faces de dé) sont définies dans [[Regles_Base]], pas ici.

> 🔄 **Tri du glossaire — 2026-08-04 (P2, D062)**
> Le glossaire a fondu. En synthèse :
> - **Intrinsèque à la taxonomie** (sort du profil, se lit au plateau) : [Mobilité], [Poursuite] et [Armure] dérivées de la case classe × type × mode. *Grille complète désormais écrite dans [[Regles_Base]] §2.4 (revue classe × type, D063) — source de vérité unique.*
> - **Fusions** : [Perforant X] → **[Relance X]** (une seule règle de relance, mêlée ou tir) · [Inamovible] → **[Inébranlable ∞]** (une valeur, pas un mot-clé de plus).
> - **Coupées** : [Réception de charge], [Mur de bouclier] (→ [Armure 1]), [Martyre], [Meute X], [Souffle de feu], [Immunisé au feu], [Immunisé au poison], [Terrain favori : X], [Rechargement], [Déploiement avancé]. Détail et renvois au §6. *([Arme de jet X], coupée à P2, a été restaurée au socle générique à P4/D068 — voir §2.)*
> - **Chaque peuple garde une signature identitaire** ; avec le badge **Élite**, la classe et le type, cela suffit à différencier les unités. Le plafond reste **1–2 règles spéciales par unité**.
> - Répercussions sur les profils, les coûts et les scénarios **renvoyées à P3 (coûts) / P4 (re-expression des rosters)** — voir §6. Les comptes-rendus de playtest ne sont pas modifiés (historique).

---

## Table des matières

1. [[#Conventions]]
2. [[#Socle générique]]
3. [[#Règles intrinsèques (dérivées de la taxonomie)]]
4. [[#4a. Badges Faction et Bannière (D092)]]
5. [[#4b. Signature — pièces bespoke]]
6. [[#Récapitulatif alphabétique]]
7. [[#Retiré au tri P2]]
8. [[#Différées — Phase 2+]]

---

## Conventions

### Notation

- **[Règle]** : nom entre crochets — standard dans tous les profils.
- **[Règle X]** : règle avec une valeur numérique (ex. [Peur 1], [Relance 2]).

### Quatre familles *(D092/D093 — Playtest #4, troisième refonte des badges)*

| Famille | Rôle | Où c'est défini |
|---|---|---|
| **Socle générique** | Vocabulaire universel disponible à tout profil (défense, relance, poursuite…) | §2 de ce document |
| **Intrinsèque** | Découle de la combinaison classe × type × mode — **ne se note pas sur le profil**, se lit au jeton/plateau | [[Regles_Base]] (§2, §6) |
| **Badge** | Faction / Légende / Leader — assignés **unité par unité**, cumulables sans plafond | §4a de ce document, [[Regles_Base]] §2.2/§2.2bis |
| **Signature** | Capacité(s) marquante(s), réservée aux **pièces bespoke uniquement** (Compagnie Grise, Mûmakil, Roi-Sorcier), hors matrice de badges | §4b de ce document |

> **Faction restaurée, changée de nature (D092).** Retirée en D090 (renvoyée aux cartes de commandement de P8), elle revient au Playtest #4 mais **plus comme trait de peuple universel** (D081/D085) : c'est désormais un **badge assigné unité par unité**, à la discrétion du concepteur (fluff — « toute unité autour d'Éomer porte [Férocité] » — ou distinction tactique — « les orques du Morannon portent [Horde] pour se distinguer des orques normaux »). Elle reprend le vocabulaire déjà existant ci-dessous (ex-§4a).
>
> **Badges : cumulables librement, sans plafond** (amende D081/D089). Une unité peut porter Faction, Légende et Leader simultanément (la figurine avec bannière n'est pas un badge, D152) si le concepteur le juge lisible pour cette unité. Les badges **Spéciale** et **Élite** (D073) sont **abandonnés** — plus de [Relance 1]/[Inébranlable 1]+Jamais Faible génériques attachés à un badge de ce nom. Nouveau badge **Bannière** = **[Inébranlable 1]**, incarné par une figurine porte-étendard visible sur le socle (pas de jeton). Défini dans [[Regles_Base]] §2.2 ; coûts dans [[Regles_Points]] §3.1 (Bannière au tarif [Inébranlable 1] existant ; Leader/Général : coût significatif à chiffrer, point ouvert P8).

### Où se résolvent les signatures

L'ordre de résolution d'un combat est celui de [[Regles_Base]] §7.1. Les signatures s'y insèrent ainsi :

1. **Avant le décompte** — relances : [Relance X], [Horde] *(sans porteur actif, D090)*.
2. **Au décompte des touches** — effets de **Couronne** (badge Leader uniquement, D089) et effets de **Pouvoir** ([Charge écrasante]… — migrées depuis Couronne, D089).
3. **Sauvegardes et réductions défensives** — [Protection] (1 touche, D193) puis [Armure] (1 dé par touche, D143, D164).
4. **Retraites** — les **Drapeaux**, plus les Drapeaux issus de la face **Pouvoir** via [Peur X] ; [Inébranlable X] (jusqu'à ∞) peut absorber le tout, quelle qu'en soit la source (facultatif, D182).

> 🎲 **Note (D089).** Toutes les règles spéciales/signature à déclenchement par face se résolvent désormais sur **Pouvoir** (y compris [Peur X], déjà le cas depuis D033, et [Charge écrasante], migrée depuis Couronne). La **Couronne** est réservée au badge **Leader** — sur une unité qui ne le porte pas, elle est sans effet. Une unité pourrait en théorie cumuler Peur (Pouvoir, intrinsèque Créature) et une autre règle à Pouvoir sur le même jet : dans ce cas les deux effets s'appliquent, chacun sur sa propre attaque (aucun cas actif ne collisionne à ce jour — voir Mûmakil, `02 - Factions/Harad.md`, où Peur ne porte que sur l'attaque de charge et [Howdah] sur un jet de tir séparé).

> 🔗 **Voir aussi** [[Regles_Base]] §2 (types et faces de dé), §7 (combat), §9 (retraite). Les anciennes tables « règles intrinsèques des types » et « priorité de résolution » de ce document sont **supprimées** : périmées par [[Regles_Base]] v0.6 (jamais-Faible au socle, double-touche retirée, 1 touche = 1 figurine/PV).

---

## Socle générique

Vocabulaire universel. Ne compte **pas** dans le plafond de signatures d'une unité, mais reste soumis au bon sens de lisibilité.

### [Armure]  *(mécanique unique de sauvegarde — D143)*

Pour chaque **touche subie** — après [Protection] le cas échéant (D164) —, le défenseur lance **1 dé spécial**. La touche est **annulée** sur un résultat **Pouvoir** — et aussi sur **Couronne** si l'unité porte le badge **Leader** (D093). Vaut contre **toute** attaque reçue, mêlée comme tir, et contre toutes les faces, Épées croisées comprises. **Ne s'applique pas aux touches de retraite bloquée** ([[Regles_Base]] §9.3, D165).

Probabilité de base : 1 face sur 6 annule chaque touche. Avec un Leader porté par l'unité, la fenêtre de sauvetage s'élargit à 2 faces sur 6 — synergie gratuite avec le badge Leader déjà payé séparément.

**Il n'y a pas de valeur X** : une unité porte [Armure] ou ne la porte pas. **Porteurs :** toute unité de classe **🔴** et tout profil de type **Créature**, dans les deux cas en **intrinsèque gratuite** (grille [[Regles_Base]] §2.4) ; plus les unités à qui un badge ou une règle la confère.

> 🔄 **Créée — P8 (D103), arbitrage Emmanuel.** Simplifie deux mécaniques disjointes (réduction déterministe de faces en mêlée / absorption de touches au tir) en une seule mécanique de jet de sauvetage, valable dans les deux cas. Premières porteuses : Mûmakil, Troll du Mordor, Roi-Sorcier sur l'ombre ailée.

> 🔄 **Généralisée — P13 (D143), après le Playtest #5.** **[Armure X] est supprimée** : la réduction statique de faces Épée n'existe plus, et avec elle disparaissent la valeur X et son nom d'usage **[Défense X]** (§4a). Le jet de sauvetage devient la mécanique de défense **unique du jeu**, pour le plancher 🔴 comme pour les Créatures. C'est la version qui a été jouée au Playtest #5 et validée à la table — le glossaire n'avait jamais transcrit l'intention complète de D103. Conséquences : les Épées croisées, jusqu'ici imparables, deviennent sauvables ; les unités rouges gagnent une protection contre le tir qu'elles n'avaient pas ; [Discipline de cohorte] (§4a) et Elladan (`Gondor_et_Fiefs`) confèrent désormais [Armure] au lieu de [Défense 1]. Aucun profil actif ne portait [Armure 2] — les Cataphractaires l'ont perdue en D072 — donc l'abandon du X ne casse aucun profil. Principe 8 : une seule mécanique de sauvegarde à retenir au lieu de deux, de noms voisins et de fonctionnements opposés.

### [Protection]  *(sans valeur depuis D193)*

Une unité en position protégée (bâtiment) ignore **1 touche** par attaque reçue après décompte des dégâts, **avant** le jet d'[Armure] (D164). Non cumulable.

> 🔄 **[Protection X] devient [Protection] — P14b (D193).** Au-delà de 1, la protection était beaucoup trop forte. Le barème ci-dessous, par type de bâtiment, est conservé pour l'historique : tout bâtiment vaut désormais [Protection].

| Position | Valeur |
|---|---|
| Ruine | 1 |
| Bâtiment solide | 2 |
| Fortification | 3 |

> 🔗 **Voir aussi** [[Terrain]] §9.

### [Inébranlable X]

Cette unité **peut ignorer jusqu'à X résultats de retraite** par attaque reçue, quelle qu'en soit la source (dés, [Peur X], cartes, effets).

**Facultatif (D182)** : c'est le camp de l'unité qui choisit, Drapeau par Drapeau, d'en ignorer ou non — il peut préférer la laisser reculer, par exemple pour la dégager. Comme l'avance et la poursuite, c'est un choix, jamais une obligation.

**Cumul (D171)** : les sources d'[Inébranlable] s'additionnent. Une unité avec bannière ([Inébranlable 1]) adjacente à un Leader ami ([Inébranlable 1] aux unités amies adjacentes) porte **[Inébranlable 2]**.

- **Convention [Inébranlable ∞]** : une unité qui ne recule **jamais** (elle ignore tout Drapeau). Remplace l'ancienne règle [Inamovible] (fusionnée en P2). Réservée aux grandes créatures ancrées et aux pièces signature — premier porteur : le Mûmakil ; **second porteur, P8 : la Garde du Roi (Rohan)**, devenue pièce entièrement signature — voir [[Rohan]] §3.

> 💡 [Inébranlable 2] face à 3 Drapeaux → recule d'1 hexagone au moins, 3 au plus, au choix de son camp. [Inébranlable ∞] → ne recule pas.

### [Poursuite X]

Alternative facultative à l'avance (voir [[Regles_Base]] §8.2) : après avoir éliminé ou fait reculer une cible adjacente **en mêlée**, se déplacer de 1 à X hexagones — selon les règles normales de mouvement, arrêt à l'entrée d'un bois, d'un gué ou d'un bâtiment compris — puis effectuer **une attaque supplémentaire** contre une unité ennemie adjacente à la nouvelle position, la cible initiale ou une autre. Une fois par tour.

L'attaque de poursuite est une **attaque complète** (D166) : elle rapporte du Pouvoir, sa cible peut riposter, et l'attaquant peut ensuite avancer — mais pas poursuivre une seconde fois.

> Intrinsèque à la Cavalerie de mêlée depuis D063 ([[Regles_Base]] §2.4) : **[Poursuite 2]** pour la légère et la standard, **[Poursuite 1]** pour la lourde.

### [Férocité]

Cette unité peut effectuer sa **riposte même si l'attaque subie la force à reculer** : elle résout d'abord la riposte, **puis** recule normalement. C'est l'exception à la condition « restée sur son hexagone » de [[Regles_Base]] §7.6.

> 💡 Attaquée avec 3 Épées + 1 Drapeau, une unité [Férocité] riposte quand même, immédiatement, avant de reculer d'1 hexagone.

### [Relance X]

Après le lancer, le joueur peut **relancer X dés** de son choix (mêlée **ou** tir, selon le mode de l'unité). Chaque dé n'est relancé qu'une fois.

> 🔄 **Fusion — P2 (D062)** : absorbe l'ancienne [Perforant X] (même mécanique de relance, jadis réservée au tir). Le **jeton de mode** indique quels dés sont relancés — un seul mot-clé à retenir. Nom historique conservé (le plus assigné). Porteurs : armes de hache lourde (Khand), gourdin du Troll, et l'archerie d'élite qui le portait sous [Perforant] (Racine Noire, Gondor).

### [Arme de jet X]

Le tour où cette unité **s'est déplacée puis attaque en mêlée**, chaque face **Arc** obtenue compte comme **une touche supplémentaire** (au lieu d'un échec) — les projectiles lancés avant le choc.

> 🔄 **Restaurée — P4 (D068)**, après avoir été coupée au tri P2 (D062) faute de porteur en attente de re-expression, puis réintégrée à l'occasion de la re-expression du Rohan (porteur d'origine : Milice lige, D044). **Sans porteur actif depuis D074** : le Rohan migre son badge Faction vers [Férocité] (pivot « badges universels »). Conservée au socle générique, réutilisable si un futur profil de mêlée veut l'identité « projectile lancé avant le choc ».

### [Mercenaire]  *(coût négatif)*

Chaque **retrait forcé** (recul de combat) de cette unité compte **double** (déplacement de recul et éventuels dégâts de collision doublés, selon la règle qui déclenche le retrait).

> ⚔️ **Lecture (D187).** Chaque Drapeau fait reculer l'unité de **2 hexagones** ; si la retraite est bloquée, elle perd 1 figurine par hexagone non parcouru, donc jusqu'à 2 par Drapeau. Les Drapeaux ignorés par [Inébranlable] ne font rien.

> 🔄 **Créée — P4 (D070)**, premier badge/règle à **coût négatif** du projet : **−2 brut**, symétrique au coût des badges positifs existants. Traduit un moral fragile et une motivation strictement pécuniaire — l'unité cède plus volontiers le terrain qu'une troupe régulière ou fidèle. Porteuse d'origine : Khand (badge Faction, D070) — généralisable à toute future troupe mercenaire d'un autre peuple.

### [Discipline de cohorte]  *(nouveau, D104 — Faction Orientaux)*

> À la fin de son activation, l'unité peut se mettre en **position défensive** (poser un marqueur dédié). Elle **renonce** à toute riposte jusqu'à sa prochaine activation, mais gagne **[Armure]** *(D143 — était [Défense 1])* et **[Inébranlable 1]** tant que le marqueur est en place. Le marqueur est retiré au début de l'activation suivante de l'unité (avant qu'elle n'agisse).

> ⚔️ **Précisions (D191).** La posture se prend **aussitôt après l'attaque** de l'unité — ou à l'étape d'attaque si, activée, elle renonce à attaquer — et se matérialise par un **jeton de position défensive** dédié. Le jeton reste en place si l'unité recule.

> 🔄 **Créée — P8 (D104), Faction Orientaux.** Remplace [Défense 1] comme trait de peuple des Orientaux — pas une posture passive gratuite : le compromis (perte de la riposte) est le prix de la solidité. Disponible en option sur les **Cohortes** (guerriers et piquiers) uniquement — ni les archers, ni les Cataphractaires, dont l'identité de peuple ne repose pas sur la formation serrée. **Coût : +2 brut** (forfait, sous la somme brute de [Défense 1]+[Inébranlable 1] = 4, remise pour la contrepartie de jeu — jugement, à confirmer au playtest).

> 🔄 **Confirmée en l'état — P13 (D142), après le Playtest #5.** La règle n'a **pas été activée une seule fois** de la partie, mais le solo est le pire juge possible d'une posture défensive : on y joue les deux camps vers l'action, et personne n'a de point à tenir comme objectif propre. L'occasion manquée a été identifiée après coup — une Cohorte de guerriers occupait un point stratégique en toute fin de partie, avec peu de chances d'être attaquée : troquer la riposte contre la solidité était exactement le bon calcul. Règle et coût inchangés ; elle est en revanche **rappelée au briefing** du joueur de Section droite du Mal, faute de s'imposer d'elle-même. Son composant défensif passe de [Défense 1] à [Armure] (D143), ce qui la renforce sans changer son prix — **point ouvert de barème**, à reprendre depuis le brut de matrice.

### [Horde]  *(troisième version, D105 — Faction Mordor)*

> Tant que l'unité est à **pleine santé** (aucune figurine perdue), elle porte **[+1 dé de combat]** et **[Inébranlable 1]**. Dès la première perte, ces deux effets disparaissent — **sans aucun effet négatif** en contrepartie (pas de passage en Faible anticipé, pas de pénalité résiduelle).

> 🔄 **Troisième version — P8 (D105).** Remplace la version D075/D081 (+1 dé à pleine santé, Faible dès la première touche — un vrai risque à double tranchant). Cette version ne punit plus, elle **récompense uniquement** la formation intacte : la horde frappe fort et ne cède pas tant qu'elle est au complet, puis retombe simplement à son profil nu — cohérent avec l'esprit « masse qui charge en bloc, se disperse sans drame une fois entamée ». Disponible en option sur **tous les orques** du roster Mordor (bandes d'orques, Uruk-hai, la nouvelle Piétaille orque — voir `Mordor.md`), y compris la Meute de cavaliers wargs par extension. **Coût : +3 brut** (forfait — sous la somme brute d'un +1 dé standard (~2-3 selon le mode) + [Inébranlable 1] (2), remise pour la conditionnalité « pleine santé seulement » — jugement, à confirmer au playtest).

---

## Règles intrinsèques (dérivées de la taxonomie)

Ces effets **ne se notent pas sur le profil** : ils découlent de la classe (couleur du jeton), du type (plateau/socle) et du mode (symbole du jeton), et se lisent d'un coup d'œil. Leur **définition de référence** — la grille complète classe × type × mode — vit dans **[[Regles_Base]] §2.4** (revue D063). Ce document n'en rappelle que le cas fondateur, à titre d'illustration :

### 🟢 Léger + mode distance → [Mobilité 1]

Toute unité **légère (🟢, 2 dés) en mode distance** décroche après avoir tiré : **après son attaque**, elle peut se déplacer de **1 hexagone supplémentaire**. Sans attaque ce tour, pas de bonus (elle bouge de son Mouvement normal).

> ⚔️ **Précisions (D163).** Le décrochage se fait **aussitôt** après l'attaque, avant qu'une autre unité attaque ; il suit les règles normales de mouvement (occupation, bord, arrêt à l'entrée d'un terrain) ; il vaut aussi après un tir à bout portant ; une **riposte** ne le déclenche jamais. Détail : [[Regles_Base]] §6.1.

> 🎲 Identité **harceleur** (tir-puis-décroche), lisible d'un coup d'œil (jeton vert + symbole distance) — plus besoin d'écrire [Mobilité 1] sur ces profils. Formule pour l'aide de jeu : *« Tu frappes, puis tu décroches. Pas d'attaque, pas de bonus. »*

> 🔄 **P2 (D062) → revue classe × type (D063)** : absorbe les anciennes assignations éparses de [Mobilité 1] (Rangers du Gondor et famille, Pillards de Khand, pisteurs orques). La grille complète est désormais écrite dans **[[Regles_Base]] §2.4** — [Mobilité] est étendue à la cavalerie légère (**2**) et standard (**1**), et [Armure 1] / [Poursuite] ajoutées aux cases lourdes et de cavalerie de mêlée. Contraste voulu avec [Double Tir] (§4), signature de l'archer **immobile** qui, lui, troque la mobilité contre le volume.

---

## 4a. Badges Faction et Bannière (D092)

*(Faction retirée en D090, restaurée en D092 sous une nature différente — badge assigné unité par unité, plus un trait de peuple universel automatique.)* Ces règles ne se lisent plus au niveau du roster mais au niveau du **profil** : le concepteur les assigne à l'unité qui les mérite, par fluff (« les compagnons d'Éomer portent [Férocité] ») ou pour distinguer deux unités autrement identiques (« les orques du Morannon portent [Horde], pas les orques de base »). Cumulables avec Bannière, Légende et Leader sans plafond. Réassignation formelle par roster (`02 - Factions/*.md`) renvoyée à **P8**.

#### [Bannière]  — *badge, nouveau (D092)*

L'unité porte **[Inébranlable 1]** (peut ignorer 1 résultat de retraite par attaque reçue, cumulable avec un autre Inébranlable déjà présent). Incarnée par une figurine porte-étendard visible sur le socle — **pas de jeton dédié**, contrairement aux autres badges.

> 🎲 Repris du jeu de plateau MESBG (bannières visibles sur les unités) : une pièce identifiable à la table sans consulter de fiche, cohérent avec le principe de lisibilité au plateau (principe 3). Coût : tarif [Inébranlable 1] existant (+2 brut, [[Regles_Points]] §3.1), à confirmer en P8.

#### [Horde]  — *badge Faction, réactivée (D092) — Mordor*

> ⚠️ **Version périmée, conservée pour l'historique.** La règle en vigueur est la troisième version (D105), au §2 : +1 dé et [Inébranlable 1] à pleine santé, sans aucun effet négatif ensuite. Correction de forme, sans numéro D.

Tant que cette unité **n'a subi aucune touche**, elle bénéficie de **+1 dé d'attaque**. Dès qu'elle subit sa **première touche**, elle perd ce bonus **et** passe immédiatement en **état Faible** ([[Regles_Base]] §2.2 : ses faces Épée cessent de toucher) — **quel que soit le nombre de figurines qu'il lui reste**, pas seulement à la dernière.

> 🎲 « Très fort au premier choc, s'effondre au premier sang » : la horde d'orques nombreuse, redoutable en masse et vite débandée dès qu'elle encaisse. Condition lisible au nombre de figurines, sans jeton. Inspirée des *Warriors* de C&C Ancients.
>
> 🔄 **Refondue — P4 (D075)** : ajoute l'entrée en état Faible **immédiate** (dès la première touche, plus seulement à la dernière figurine) à l'ancien effet (+1 dé à pleine santé, D032 ; perte de [Inébranlable 1], D071). Coût ramené de 2 à **1** (forfait) — le nouveau malus (Faible prématuré) est une contrepartie réelle, pas seulement la perte d'un bonus. Toujours provisoire, non testé sous cette forme.
>
> 🔄 **Restriction de portée levée (D075)** : jusqu'ici réservée à l'infanterie orque de mêlée (D032, jamais la cavalerie ni les bêtes), la règle est désormais aussi assignée à la Meute de cavaliers wargs de Mordor — la restriction D032 est supersédée pour ce cas précis, à l'appréciation de chaque peuple.
>
> 🔄 **Étendue à toute l'infanterie de mêlée du roster, Uruk-hai compris — P7c (D081).** Auparavant l'Uruk-hai en était explicitement exclu (« exception steadfast », D035) : il porte désormais [Horde] comme trait de Faction, badge Élite en plus (Jamais Faible neutralise le volet Faible-immédiate de la règle — l'Uruk-hai profite du +1 dé à pleine santé sans jamais en subir la contrepartie, cohérent avec son statut d'élite qui ne rompt pas). **Reste hors périmètre : la Bande de pisteurs orques** (tir) — sur une unité qui ne porte pas de faces Épée actives, le volet Faible de [Horde] ne mord pas, ce qui en ferait un bonus sans contrepartie ; exclue par choix, pas par oubli.

#### [Poison]  — *badge Faction, réactivée (D092) — Harad*

Quand cette unité attaque ou riposte, chaque face **Pouvoir** **empoisonne** sa cible, **sans la toucher** : posez le jeton *Empoisonnée* à côté d'elle. **Toute attaque ou riposte contre une unité empoisonnée touche aussi sur Pouvoir**, que l'attaquant porte [Poison] ou non. Le jeton reste jusqu'à la déroute ; une unité n'est empoisonnée qu'une fois. Sur une cible empoisonnée, le Pouvoir touche et déclenche aussi la règle de l'attaquant ([Peur]…).

> 🔄 **Refondue — P14b (D194).** Remplace la version D089 (« chaque Pouvoir inflige 1 touche supplémentaire ») : retour à la règle d'origine du système, le poison qui affaiblit la cible pour toute l'armée. Forfait de +1 brut **à revoir en P14d** (point ouvert de barème).

> 🎲 Ancien fil conducteur du Harad (flèches et lames empoisonnées). Porté par tout le roster d'escorte et la volée du Mûmakil ([Howdah]) jusqu'à D090 — retiré des deux, y compris du Mûmakil (`02 - Factions/Harad.md`).

#### ~~[Défense X]~~  — *supprimée (D143)*

Nom d'usage d'[Armure X] tant que celle-ci existait. **[Armure X] ayant disparu (§2, D143), [Défense X] disparaît avec elle** : partout où elle était portée, lire **[Armure]**. Concernés : [Discipline de cohorte] (ci-dessous) et Elladan, dans la Compagnie Grise (`Gondor_et_Fiefs`).

> 🔄 **Historique conservé.** Réactivée en badge Faction à D092, étendue à tout le roster des deux peuples à P7c (D081), puis abandonnée par Gondor au profit de [Relance 1] à P8 et par les Orientaux au profit de [Discipline de cohorte] (D104). Elle ne subsistait plus que comme composant de cette dernière et sur Elladan — les deux basculent sur [Armure] à D143.

#### [Férocité]  — *badge Faction, réactivée (D092) — Rohan*

Cette unité peut effectuer sa riposte même si l'attaque subie la force à reculer (voir §2, socle générique) — l'exception à la condition « restée sur son hexagone ».

> 🎲 Au Playtest #4, assignée par fluff aux unités entourant Éomer plutôt qu'à tout le roster — reflète le retour au principe « badge par unité », pas trait de peuple. Traduit la vaillance désespérée du Rohan mieux qu'une arme ou une armure.

#### [Mercenaire]  — *badge Faction, réactivée (D092) — Khand*  *(coût négatif)*

Chaque retrait forcé (recul de combat) de cette unité compte double (voir §2, socle générique) : chaque Drapeau = 2 hexagones de retraite (lecture D187).

> 🎲 Assignable aux troupes mercenaires et pillards de Khand. **L'Aurige de Khand ne le porte pas** : seul corps régulier du peuple, pas un mercenaire — exclusion par identité (D070).

#### [Mur de bouclier]  — *sans porteur actif*

Tant que cette unité n'a subi aucune touche, elle bénéficie de [Protection 1] (ignore 1 touche par attaque reçue, mêlée ou tir). Dès qu'elle subit sa première touche, la formation est rompue : la protection disparaît définitivement.

> 🎲 Le mur tient tant que la ligne n'est pas percée, puis s'effondre d'un coup — même patron que [Horde]. **Sans porteur depuis P7c (D081)**, toujours sans porteur au Playtest #4 (les Orientaux ont utilisé [Défense X] à la place). Conservée au glossaire — réutilisable si un futur profil ou peuple veut l'identité « formation qui tient tant qu'elle n'est pas percée ».

#### [Double Tir]  — *sans porteur actif*

Si cette unité **ne s'est pas déplacée** ce tour, elle effectue une **seconde attaque à distance** (même cible ou une autre, à portée et en ligne de vue).

> 🎲 La discipline de la ligne qui tient sa position et double la salve — miroir de l'archer **mobile** (intrinsèque [Mobilité 1], §3). Sans porteur depuis P4/D072 (les Orientaux redeviennent un profil standard, sans règle bespoke). Conservée au glossaire — réutilisable si un futur profil veut l'identité « archer immobile qui double la salve ».

## 4b. Signature — pièces bespoke

Règles propres, **hors matrice de badges**, réservées aux pièces qui ne se ramènent pas à une combinaison classe × type × mode + badges standard. Deux porteuses actives à ce stade : **La Compagnie Grise** (Gondor) et **le Mûmakil** (Harad). *(Troll du Mordor et Aurige de Khand : candidats évoqués au Playtest #3, confirmés en matrice standard — D081/P7c, pas de statut bespoke.)*

### Signatures de pièce unique

#### [Peur X]  — *intrinsèque du type Créature*

Chaque face **Pouvoir** obtenue en attaque compte comme **X Drapeaux** contre la cible (au lieu d'un échec). N'inflige **aucune touche** : la Peur fait rompre, elle ne tue pas. Annulable par l'[Inébranlable X] de la cible.

> 🎲 Réutilise la face Pouvoir (morte par défaut) et pose le premier jalon de la couche Leadership (Phase 2, formalisée D093).
>
> 🔄 **Devenue intrinsèque au type Créature — P4 (D071)** : **toute créature porte [Peur 1] et [Armure 1] sans supplément de coût** — ce n'est plus une signature à assigner unité par unité (voir [[Regles_Base]] §2.3, à ajouter). Première application : Troll du Mordor. S'applique aussi au Mûmakil (Harad), sans redondance avec ses règles bespoke déjà en place ([Howdah], [Charge écrasante], [Inébranlable ∞]).

#### ~~[Terreur]~~  — *supprimée (D185)*

> 🔄 **Supprimée — P14b (D185).** [Terreur] était exactement [Peur 2] : le Roi-Sorcier porte désormais **[Peur 2]**, même mécanique, même coût. Texte d'origine conservé ci-dessous pour l'historique.

Chaque face **Pouvoir** obtenue en attaque compte comme **2 Drapeaux** contre la cible (au lieu d'un échec). Comme [Peur X], n'inflige **aucune touche** — la Terreur fait rompre, elle ne tue pas. Annulable par l'[Inébranlable X] de la cible.

> 🎲 **Version renforcée de [Peur X]**, X fixé à 2 plutôt que gradué — sort de la différée « Terreur (X élevé) » évoquée depuis D062 §7. Réservée aux figures de terreur pure du récit (Nazgûl, Roi-Sorcier) : premier porteur, le **Roi-Sorcier sur l'ombre ailée** (§4b), validé au Playtest #4.

#### [Archer en mêlée]  — *Compagnie Grise (Legolas), redevenu actif P8 — défini au livret de référence (D186)*

Les faces **Arc** infligent aussi une touche lors d'une attaque de **mêlée** (normalement inertes en mêlée).

> 🎲 Précision hors norme, dangereuse jusqu'au corps à corps. **Sans porteur de P4/D073 à P8** (la Compagnie Grise l'avait remplacé par le badge Légende) — **redevient actif P8** : la Compagnie Grise repasse en pièce bespoke à règles nommées par figurine, et Legolas la porte à nouveau tant qu'il est présent (voir [[Gondor_et_Fiefs]] §3).

#### [Vigilant]  — *Roi-Sorcier sur l'ombre ailée (Mordor) — défini au livret de référence (D186)*

La cible d'une attaque de cette unité **ne peut pas riposter**, quelle que soit l'issue. Mêlée ou tir à bout portant.

> 🎲 Adaptée des *Riverwatch Riders* (BattleLore V2), où elle servait la cavalerie légère de harcèlement qui frappe et se replace sans laisser l'adversaire répliquer.
>
> 🔄 **Attribution corrigée — P13.** Portée par l'**Éored d'éclaireur** du Rohan jusqu'à la simplification radicale du roster (D101/D102), qui a réduit le menu de l'éored à Faction et Bannière. Son **seul porteur actif est désormais le Roi-Sorcier** (§4b). Correction de forme, sans numéro D : l'attribution périmée traînait depuis le 23 août.

#### [Prise de flanc]  — *sans porteur actif*

Tant qu'une **unité ennemie** est **adjacente** à cette unité, chaque **autre unité amie** attaquant cette ennemie ajoute **1 dé**. Cette unité n'en profite pas pour ses propres attaques. Les sources multiples se cumulent (1 dé chacune).

> 🎲 Rôle de **soutien** (pas de dégât propre) : le cavalier tient la faille ouverte, les lances plus lourdes l'exploitent. Second mot-clé des *Riverwatch Riders*, séparé de [Vigilant].
>
> 🔄 **Sans porteur actif — corrigé en P13.** Signature de l'**Éored de cavalier** du Rohan jusqu'à D101/D102, qui l'a retirée du menu du peuple. **Plus aucune unité ne la porte** depuis le 23 août ; conservée au glossaire, réutilisable. Correction de forme, sans numéro D.

#### [Peur 1 contre les bannières vertes]  — *Aurige de Khand, nouveau P8 (D106)*

Contre une unité de classe **🟢** uniquement, chaque face **Pouvoir** obtenue en attaque compte comme **1 Drapeau** (au lieu d'un échec). Sans effet contre les classes 🔵/🔴. N'inflige aucune touche — comme [Peur X], ça fait rompre, pas mourir.

> 🎲 **Créée — P8, arbitrage Emmanuel.** Le fracas du char devant des troupes légères, peu aguerries, qui n'ont jamais affronté ça — sans effet sur des troupes plus lourdes, habituées au choc. Bespoke, ciblée sur une classe plutôt que sur toute cible — **coût : +2 brut**, en dessous du tarif d'un [Peur X] universel puisque la portée est restreinte à un tiers du roster adverse (jugement, à confirmer au playtest).

#### [Plateforme de tir X]  — *sans porteur actif*

En plus de son attaque normale, cette unité effectue **une attaque de tir de X dés**, portée **1–3**, en ligne de vue, **qu'elle se soit déplacée ou non**. Une seule par activation.

> 🎲 Le tir depuis un véhicule en mouvement (char, howdah). Distincte de [Double Tir] (qui exige l'immobilité). [Howdah] en est la déclinaison Mûmakil. **Sans porteur depuis P4/D070** : l'Aurige de Khand, seul profil à l'avoir jamais portée, devient cavalerie standard (abandon du type Chars pour cette pièce). Conservée au glossaire — réutilisable si un futur char apparaît au roster d'un autre peuple.

### Signatures bespoke — Mûmakil

Règles **propres au Mûmakil**, non transférables (l'unité est chiffrée par équivalence d'impact, pas à la formule). Le Mûmakil porte aussi **[Inébranlable ∞]** (socle, ex-[Inamovible]) et, depuis P5 (D079), **[Protection 1] contre le tir uniquement** (formalise le houserule appliqué au Playtest #2, où la bête avait été traitée comme cible molle) — *supersédée par [Armure] depuis D103 (`[[Harad]]` §3) ; correction de forme, sans numéro D.*

#### [Charge écrasante]  *(bespoke)*

À son activation, le Mûmakil **DOIT** effectuer un déplacement complet de **2 hexagones** (1 + 1) vers l'hexagone de tête visé, **sans tenir compte** des figurines présentes. Chaque unité dont un hexagone est traversé subit une **attaque de 4 dés** où **chaque Pouvoir donne, au choix du camp qui contrôle le Mûmakil, 1 touche ou 1 Drapeau de plus ([Peur 1])** *(D200)* ; cela se passe **en phase de mouvement — pas de combat, aucune riposte**. Toute **cavalerie** repoussée recule du **double**. S'il reste des unités gênantes non détruites/repoussées, il s'arrête au dernier hexagone libre. **Aucune attaque de mêlée en phase d'attaque.**

> 🎲 Choc de masse réservé à la grande créature, en phase de mouvement (l'usage annoncé lors du retrait de l'ancienne [Charge écrasante] générique, D043→D054). Le gabarit 1-2-1 ne pivote pas (translation pure).

#### [Bête incontrôlable]  *(bespoke, refondue P5/D079)*

Le Mûmakil entre en **Furie** dès qu'il tombe à **son dernier point de vie (1 PV)** — pas de test de déclenchement, l'état est automatique. Tant qu'il est à 1 PV : **chaque tour, un tirage à pile ou face détermine qui contrôle la bête** ce tour-là (Mal ou Bien). Quel que soit le résultat, **le Mûmakil s'active obligatoirement au tour du Mal, sans consommer de carte de commandement** (activation gratuite) ; si le tirage désigne le Bien, c'est lui qui dirige le mouvement et l'attaque ce tour-là, comme une de ses propres figurines. Pas de test de reprise : la Furie dure jusqu'à la mort de la bête.

> 🎲 **Refonte D079.** L'ancienne version (test de déclenchement ET de reprise indexés aux PV restants) créait une spirale jugée trop punitive à la lecture (jamais déclenchée au Playtest #2) : plus la bête était blessée, moins elle avait de dés pour se reprendre. La refonte remplace la probabilité graduelle par un état binaire au seuil critique — plus simple, plus mémorisable, et cohérent avec l'image d'une bête à l'agonie qui ne se calme plus.

#### [Howdah]  *(bespoke)*

**[Howdah] = [Plateforme de tir 2]** : une attaque de tir de **2 dés**, portée **1–3**, en plus de la mêlée. *([Poison] retiré, D090 — c'était le trait de Faction du Harad, désormais sans porteur ; aucune collision avec [Peur 1] du Mûmakil, puisque Peur ne s'applique qu'à son attaque de charge, un jet distinct du tir de Howdah.)*

### Signatures bespoke — Roi-Sorcier sur l'ombre ailée *(nouveau, D095)*

Nouveau profil signature, type **Créature**, créé pour le Playtest #4 (Mordor). Non encore chiffré ni intégré à `02 - Factions/Mordor.md` — repricing et intégration formelle renvoyés à **P8**.

- **6 PV**, **4 dés d'attaque** (classe 🔴).
- **[Peur 2]** (ex-[Terreur], D185) : chaque Pouvoir = 2 Drapeaux.
- **[Vigilant]** (socle, §2) : ne peut jamais subir de riposte.
- **[Vol 4]** *(mot-clé [Vol X] défini au livret de référence, D186)* : à son activation, se déplace de **4 hexagones** sans tenir compte des figurines présentes sur le trajet (traverse librement unités et terrain). Sa **ligne de vue** est toujours dégagée, dans les deux sens, comme celle du Mûmakil (D207).
- **Intrinsèques Créature** (D071, D143) : [Armure], [Peur 1] — [Peur 2] du profil remplace [Peur 1] (D185).

> 🎲 **« Machine de terreur »** (verdict du Playtest #4) — a joué son rôle de pièce de rupture, mobile et intouchable au contre. Porte, en plus de ce profil générique, une règle strictement propre au scénario Pelennor (bonus contre l'unité de Théoden) : voir `[[Playtest4_Compte-rendu]]` et le document de scénario `03 - Scénarios/`, pas ce glossaire.

---

## Récapitulatif alphabétique

| Règle | Famille | Résumé |
|---|---|---|
| **[Archer en mêlée]** | Mot-clé du livret de référence (D186) — porteur : Legolas (Compagnie Grise) | Les faces Arc touchent aussi en mêlée |
| **[Arme de jet X]** | Socle *(sans porteur actif)* | Le tour où l'unité s'est déplacée puis attaque en mêlée, chaque Arc compte aussi comme touche |
| **[Relance X]** | Socle | Relance X dés (mêlée ou tir) — absorbe l'ex-[Perforant X] |
| **[Armure]** | Socle *(mécanique unique de sauvegarde, D143)* | 1 dé par touche subie, annulée sur Pouvoir — ou Pouvoir/Couronne avec un Leader ; mêlée et tir |
| **[Bannière]** | Badge *(nouveau, D092)* | [Inébranlable 1], incarné par une figurine porte-étendard visible (pas de jeton) |
| **[Bête incontrôlable]** | Signature bespoke (Mûmakil) | À 1 PV (dernier point) : Furie automatique, contrôle à pile ou face chaque tour, activation gratuite garantie au tour du Mal (refondue D079) |
| **[Charge écrasante]** | Signature bespoke (Mûmakil) | Charge de 2 hex en mouvement : 4 dés (Pouvoir = touche, migré depuis Couronne D089) sur le trajet, sans riposte |
| **[Double Tir]** | Sans porteur actif | Seconde attaque à distance si non déplacé |
| ~~**[Défense X]**~~ | **Supprimée (D143)** | Lire [Armure] partout où elle était portée |
| **[Férocité]** | Badge Faction, réactivée (D092) — Rohan *(aussi disponible au socle)* | Riposte même en cas de recul forcé, puis recule |
| **[Horde]** | Badge Faction (D092) — Mordor | +1 dé et [Inébranlable 1] à pleine santé, sans effet négatif ensuite — troisième version, D105 |
| **[Howdah]** | Signature bespoke (Mûmakil) | = [Plateforme de tir 2] *([Poison] retiré, D090)* |
| **[Inébranlable X]** | Socle | Peut ignorer jusqu'à X retraites, au choix (D182) ; ∞ = ne recule jamais, ex-[Inamovible] |
| **[Leader]** | Badge *(formalisé D093, sort de la réserve Phase 2)* | Touche aussi sur Couronne ; [Inébranlable 1] à son unité + unités amies adjacentes ; statut Général et valeur de Destin possibles — [[Regles_Base]] §2.2bis |
| **[Mercenaire]** | Badge Faction, réactivée (D092) — Khand *(coût négatif)* | Chaque Drapeau = 2 hexagones de retraite (D187) |
| **[Mobilité X]** | Intrinsèque (tir léger/monté) | Déplacement +X hex après avoir attaqué — grille [[Regles_Base]] §2.4 |
| **[Mur de bouclier]** | Sans porteur actif *(depuis P7c/D081, confirmé au Playtest #4)* | [Protection 1] tant qu'aucune touche subie, perdue définitivement à la 1ʳᵉ |
| **[Poursuite X]** *(intrinsèque)* | Intrinsèque (cavalerie de mêlée, Chars compris — D183) | 2 en 🟢/🔵, 1 en 🔴 — grille [[Regles_Base]] §2.4 |
| **[Armure]** *(intrinsèque)* | Intrinsèque (lourd 🔴 + type Créature) | Gratuite sur toute unité 🔴 et toute Créature — grille [[Regles_Base]] §2.4 (D071, D143) |
| **[Peur X]** | Intrinsèque (type Créature) | Chaque Pouvoir = X Drapeaux (n'inflige pas de touche) — devenue intrinsèque P4/D071, plus une signature à assigner |
| **[Plateforme de tir X]** | Sans porteur actif | Tir de X dés (portée 1–3) en plus de l'attaque, 1×/activation |
| **[Poison]** | Badge Faction (Harad, option depuis D101) | Pouvoir → jeton Empoisonnée ; toute attaque contre une cible empoisonnée touche aussi sur Pouvoir (D194) |
| **[Poursuite X]** | Socle | Alternative à l'avance : déplacement + attaque supplémentaire |
| ~~**[Terreur]**~~ | **Supprimée (D185)** | Lire [Peur 2] |
| **[Vol X]** | Mot-clé du livret de référence (D186) | Déplacement jusqu'à X hex en survolant unités et terrain — porteur : Roi-Sorcier sur l'ombre ailée ([Vol 4]) |
| **[Prise de flanc]** | Sans porteur actif *(depuis D101/D102)* | +1 dé aux attaques amies contre une ennemie adjacente à cette unité |
| **[Protection]** | Socle *(sans valeur, D193)* | Ignore 1 touche par attaque (bâtiment) |
| **[Vigilant]** | Mot-clé du livret de référence (D186) — porteur : Roi-Sorcier | La cible de cette unité ne peut pas riposter |

---

## Retiré au tri P2

Traçabilité des règles sorties du glossaire actif le 2026-08-04 (D062).

| Règle | Sort | Renvoi / remplacement |
|---|---|---|
| **[Perforant X]** | Fusionnée | → **[Relance X]** (relance X, mêlée ou tir) |
| **[Inamovible]** | Fusionnée | → **[Inébranlable ∞]** |
| **[Mobilité X]** | Devenue intrinsèque | → 🟢 distance (§3) — plus un mot-clé de profil |
| **[Mur de bouclier]** | **Restaurée (D077)** | → refondue en signature conditionnelle Orientaux, voir §Signatures de peuple |
| **[Réception de charge]** | Coupée | — (bonus de riposte accroché à l'action la plus oubliée à la table) |
| **[Arme de jet X]** | Coupée puis **restaurée** | → socle générique (P4, D068), voir §2 — coupure P2 caduque |
| **[Martyre]** | Coupée | Jamais assignée |
| **[Meute X]** | Coupée | Candidate créature en Phase 2 |
| **[Souffle de feu]** | Coupée | Ré-skinnable sur [Poison] si une unité de feu apparaît |
| **[Immunisé au feu]** | Coupée | Sans objet ([Souffle de feu] coupée) |
| **[Immunisé au poison]** | Coupée | Géré au cas par cas si nécessaire |
| **[Terrain favori : X]** | Coupée | → document [[Terrain]] |
| **[Rechargement]** | Coupée | Artillerie hors périmètre v1 ([[Regles_Base]]) |
| **[Déploiement avancé]** | Coupée | Retrait déjà acté (D047), ici formalisé |

> ⚠️ **Répercussions différées (conscientes, non omises).** Le retrait des règles coupées des **profils** (`02 - Factions/*`), le passage d'Easterling à [Armure 1], la mise à jour de **[[Regles_Points]]** (coûts des règles fusionnées/coupées) et l'ajustement des **scénarios** (`03 - Scénarios/*`) relèvent de **P3 (coûts)** et **P4 (re-expression des 6 rosters)**, conformément à D060 — pas de retouche piecemeal de fichiers voués à être réécrits. Les **comptes-rendus de playtest** (`05 - Playtest/*`) ne sont jamais modifiés (historique).

---

## Différées — Phase 2+

| Règle | Description préliminaire | Statut |
|---|---|---|
| **[Piétinement en zone]** | Attaque touchant plusieurs hexagones adjacents — grandes créatures | ⏳ Phase 2 |
| **Générosité/malus Espoir-Désespoir sur l'Arcane** | Piste initiale de D001/D034 (dé custom par camp) — non retenue, remplacée par le badge Leader (D093) | ~~Abandonnée~~ → **réactivée (D133)** |

> 🔄 **Espoir/Désespoir réactivé (D133).** La ligne ci-dessus est conservée telle qu'elle a été écrite — l'historique ne se réécrit pas — mais son statut a changé le 2026-09-10. La piste revient, sous une forme qui n'est plus une « générosité/malus » mais une **réserve de commandement** : chaque face Arcane obtenue rapporte 1 point à son camp, effet déclenché ou non, et ces points s'échangent contre des activations d'unités supplémentaires. Elle ne remplace pas le badge Leader, qui reste inchangé, et elle ne modifie **aucune** des règles déclenchées par l'Arcane de ce document ([Peur X], [Terreur], [Poison], [Armure], [Charge écrasante]) : celles-ci se résolvent exactement comme avant, et le point est gagné en plus. Règle complète : [[Regles_Base]] §5.6.

> ✅ **[Terreur]** (D094) et **[Vol]** (D095, bespoke Roi-Sorcier) sont sorties de cette table — actives depuis le Playtest #4, voir §4b. La couche **Leadership** (D012/D034) est désormais couverte par le badge **Leader** (D093, [[Regles_Base]] §2.2bis) : Général, Destin — pas de dé-randomisation ni de mécanique Espoir/Désespoir séparée, le badge Leader ferme directement les deux points ouverts laissés par D034.

---

> 🔗 **Voir aussi** [[Regles_Base]] — [[Terrain]] — [[Regles_Points]] — [[Document_de_cadrage]]

---

*Version : 0.45 — Phase 1 — 2026-11-29. **D207** : la ligne de vue d'une unité dotée de [Vol X], donc du Roi-Sorcier, est toujours dégagée, dans les deux sens (§4b).*

*Version : 0.44 — Phase 1 — 2026-10-20. **D200** : [Charge écrasante], chaque Pouvoir donne au choix 1 touche ou 1 Drapeau ([Peur 1]), jamais les deux.*

*Version : 0.43 — Phase 1 — 2026-10-17. **D193** : [Protection X] devient [Protection], 1 touche, non cumulable ; ordre de résolution corrigé ([Protection] avant [Armure], conforme à D164). **D194** : [Poison] refondu, jeton Empoisonnée. Correction de forme, sans numéro D : la [Protection 1] contre le tir du Mûmakil est signalée comme supersédée par [Armure] (D103).*

*Version : 0.42 — Phase 1 — 2026-10-17. **P14b.** **D185** : [Terreur] supprimée, le Roi-Sorcier porte [Peur 2]. **D186** : [Vigilant], [Vol X] (Roi-Sorcier [Vol 4]) et [Archer en mêlée] sont des mots-clés du livret de référence. **D187** : lecture de [Mercenaire], chaque Drapeau = 2 hexagones. **D191** : [Discipline de cohorte] se prend après l'attaque, jeton dédié. Corrections de forme, sans numéro D : la version périmée de [Horde] au §4a est signalée comme telle (règle en vigueur : D105, §2) ; récapitulatif — [Horde] alignée sur D105, [Poison] n'est plus « sans porteur actif ».*

*Version : 0.41 — Phase 1 — 2026-10-05. **D183** : les Chars portent les intrinsèques de la Cavalerie ; porteurs de [Poursuite X] précisés au récapitulatif.*

*Version : 0.40 — Phase 1 — 2026-10-04. **D182 — [Inébranlable X] est facultatif** : le camp de l'unité choisit, Drapeau par Drapeau, d'en ignorer jusqu'à X. Exemple et récapitulatif mis à jour. [Poursuite X] dite explicitement « alternative facultative » à l'avance, sans changement de mécanique. La convention [Inébranlable ∞] (Mûmakil, Garde du Roi) reste inchangée : ne recule jamais.*

*Version : 0.39 — Phase 1 — 2026-09-30. **P14a.5.** **D164** : [Protection X] avant [Armure]. **D165** : [Armure] ne sauve pas les touches de retraite bloquée. **D166** : [Poursuite X] — déplacement aux règles normales, attaque de poursuite complète, cible initiale possible. **D171** : les sources d'[Inébranlable X] s'additionnent. Correction de forme, sans numéro D : la note de [Poursuite X] la disait encore « pas un trait automatique de la Cavalerie », périmée depuis D063 qui l'a rendue intrinsèque à la Cavalerie de mêlée.*

*Version : 0.38 — Phase 1 — 2026-09-28. **D163** — précisions sur [Mobilité X] au §3 (déclenchement aussitôt après l'attaque, règles normales de mouvement, bout portant, pas de riposte).*

*Version 0.37 — Phase 1 — 2026-09-27. **D158 — la contre-attaque de combat devient la riposte**, sans changement de mécanique (« riposter », « subir une riposte »). La carte de commandement *Contre-attaque* garde son nom.*

*Version 0.36 — Phase 1 — 2026-09-24. **D152 — le texte suit le matériel réellement utilisé**, sans changement de mécanique. La figurine avec bannière n'est plus un badge : table des conventions et encadré « Badges ».*

*Version 0.35 — Phase 1 — 2026-09-23. **D149 — la face Cible devient la face Arc**, conformément au dé réellement utilisé. Renommage sans changement de mécanique : [Arme de jet X], [Archer en mêlée], récapitulatif alphabétique.*

*Version 0.34 — Phase 1 — 2026-09-23. **D148 — la face Arcane devient la face Pouvoir, et la réserve d'Espoir/Désespoir devient la réserve de Pouvoir**, un seul nom pour les deux camps (seul le graphisme change : Rune de Gandalf / Œil de Sauron, sur le dé comme sur le jeton). Renommage sans changement de mécanique : ordre de résolution, [Armure], [Poison], [Peur X], [Terreur], [Peur 1 contre les bannières vertes], [Charge écrasante], récapitulatif alphabétique. La section « Différées — Phase 2+ » est conservée telle quelle (historique).*

*Version 0.33 — Phase 1 — 2026-09-19. **P13 — correctifs du Playtest #5 (D139, D142, D143).** **D143 — [Armure X] supprimée, mécanique de sauvegarde unique.** L'entrée §2 [Armure X] et l'entrée §2 [Armure] (sans X) fusionnent en une seule : 1 dé par touche subie, annulée sur Arcane — ou Arcane/Couronne avec un Leader — valable en mêlée comme au tir, sans valeur X, intrinsèque et gratuite sur tout 🔴 et toute Créature. **[Défense X] disparaît avec elle** (§4a barrée, historique conservé) : [Discipline de cohorte] et Elladan confèrent désormais [Armure]. Ordre de résolution (§2), récapitulatif alphabétique et entrée du Roi-Sorcier alignés. C'est la version jouée et validée au Playtest #5 : le glossaire n'avait jamais transcrit l'intention complète de D103. **D142** : [Discipline de cohorte] confirmée en l'état, jamais activée en solo mais non invalidée — note ajoutée, coût inchangé, point ouvert de barème signalé. **D139** : aucune modification nécessaire, [Charge écrasante] écrivait déjà que l'impact se résout en phase de mouvement, sans contre-attaque — la décision **confirme** le texte existant. **Corrections de forme, sans numéro D** : [Vigilant] n'est plus attribuée à l'Éored d'éclaireur mais au **Roi-Sorcier**, seul porteur depuis D101/D102 ; [Prise de flanc] passe **sans porteur actif**. Ces deux attributions périmées étaient signalées depuis P10b. **Correction de frontmatter** : la version y était restée à 0.31 alors que le changelog portait déjà 0.32 (bump oublié le 10/09) — corrigée ici à 0.33.*

*Version 0.32 — Phase 1 — 2026-09-10. **D133 — la piste Espoir/Désespoir sort des règles abandonnées.** Le §« Différées — Phase 2+ » garde sa ligne d'origine, barrée et annotée « réactivée (D133) », suivie d'une note expliquant sous quelle forme elle revient : une réserve de commandement alimentée par les faces Arcane, et non la générosité/malus envisagée en D001/D034. **Aucune règle de ce document n'est modifiée** — [Peur X], [Terreur], [Poison], [Armure] et [Charge écrasante] se résolvent à l'identique, le point d'Espoir/Désespoir s'ajoutant à leur effet. Correction cosmétique associée : aucune.*

*Version 0.31 — Phase 1 — 2026-08-23. **P8 — Simplification radicale (D103-D106), retouches de rosters.** Nouvelle règle **[Armure]** (sans X, D103) : remplace [Armure 1]+[Protection 1] pour le seul type Créature — jet de sauvetage 1d6, annule sur Arcane (+Couronne si Leader), reste intrinsèque (gratuit). Nouvelle **[Discipline de cohorte]** (D104, Faction Orientaux) : posture défensive activée, renonce à la riposte contre [Défense 1]+[Inébranlable 1], +2 brut. **[Horde]** troisième version (D105, Faction Mordor) : +1 dé et Inébranlable 1 à pleine santé seulement, plus aucun effet négatif ensuite, +3 brut. Nouvelle signature bespoke **[Peur 1 contre les bannières vertes]** (D106, Aurige de Khand), +2 brut. [Archer en mêlée] redevient actif (Legolas, Compagnie Grise repassée en pièce bespoke à règles nommées). [Inébranlable ∞] gagne un second porteur (Garde du Roi, Rohan, devenue pièce signature).*

*Version 0.30 — Phase 1 — 2026-08-22. **Playtest #4 joué — troisième refonte des badges (D092) et formalisation du badge Leader (D093).** §4a renommé « Badges Faction et Bannière » : Faction revient (retirée D090) mais comme badge assigné **unité par unité**, plus un trait de peuple ; Spéciale et Élite (D073) abandonnés ; nouveau badge **Bannière** ([Inébranlable 1], figurine porte-étendard). Tous les badges cumulables sans plafond. Badge **Leader** sort de la réserve Phase 2 : mécanique complète en [[Regles_Base]] §2.2bis (Général, Destin). Nouvelle règle **[Terreur]** (D094, Arcane = 2 Drapeaux) et nouveau profil bespoke **Roi-Sorcier sur l'ombre ailée** (D095, première application de [Vol]) ajoutés en §4b. Table « Différées Phase 2+ » allégée (Terreur/Vol activées, couche Leadership couverte par le badge Leader). Récapitulatif alphabétique et table des quatre familles mis à jour. Réassignation formelle des badges dans les 6 rosters renvoyée à **P8**. Voir `[[Playtest4_Compte-rendu]]`.*

*Version 0.29 — Phase 1 — 2026-08-18. **Pivot jeton/badges (D089) et retrait de la famille Faction (D090).** §4a renommé « Anciennes règles de Faction — retirées » : [Horde], [Poison], [Défense X], [Férocité], [Mercenaire] passent sans porteur actif, conservées pour réassignation en P8 (cartes de commandement par faction). Table « Quatre familles » → « Trois familles ». Migration Couronne→Arcane pour toutes les règles spéciales/signature à déclenchement par face ([Charge écrasante], [Poison]) — la Couronne est réservée au nouveau badge **Leader** (D089, slot réservé Phase 2). [Howdah] (Mûmakil) perd son volet Poison. Récapitulatif alphabétique et ordre de résolution des signatures mis à jour.*

*Version 0.27 — Phase 1 — 2026-08-13. **Collapse du système de badges (D080/D081, tâche P7c).** Nouvelle famille **Faction** (§4a) séparée de **Signature** (§4b) : la Faction devient un trait de peuple imprimé une fois, plus un badge ; la Signature se réserve désormais aux seules pièces bespoke (Compagnie Grise, Mûmakil). [Horde] étendue à l'Uruk-hai (Mordor), exclut toujours la Bande de pisteurs orques. Nouvelle entrée **[Défense X]**, nom d'usage d'[Armure X] en Faction Gondor/Orientaux, universel sur les deux rosters. **[Mur de bouclier] redevient sans porteur actif** (les Orientaux reviennent au miroir mécanique de Gondor). Table des matières, conventions et récapitulatif alphabétique alignés.*

*Version 0.26 — Phase 1 — 2026-08-09. **Refonte P5 du Mûmakil (D079).** [Bête incontrôlable] réécrite : la Furie devient un état déterministe déclenché à 1 PV (dernier point de vie), fini le test de probabilité indexé aux PV restants jugé trop punitif (spirale, jamais déclenchée en PT2). Contrôle tiré à pile ou face chaque tour ; activation garantie et gratuite au tour du Mal (sans carte de commandement). Le Mûmakil porte désormais aussi [Protection 1] contre le tir uniquement (formalise le houserule PT2).*

*Version 0.15 — Phase 1 — 2026-08-04. **Tri du glossaire (P2, D062).** Le document devient la référence des signatures. Créé un socle générique ([Armure X], [Protection X], [Inébranlable X] + convention ∞, [Poursuite X], [Férocité], [Relance X]) et une section « intrinsèques » (🟢 distance → [Mobilité 1], à écrire dans [[Regles_Base]] à la revue classe × type). Fusions : [Perforant X] → [Relance X] ; [Inamovible] → [Inébranlable ∞]. Coupées : [Réception de charge], [Mur de bouclier] (→ [Armure 1]), [Arme de jet X], [Martyre], [Meute X], [Souffle de feu], [Immunisé au feu], [Immunisé au poison], [Terrain favori : X], [Rechargement], [Déploiement avancé]. Signatures conservées, groupées par peuple / pièce unique / bespoke Mûmakil. Supprimé les tables « intrinsèques des types » et « priorité de résolution » (périmées par [[Regles_Base]] v0.6). Répercussions profils/coûts/scénarios renvoyées à P3–P4.*

*Version 0.16 — Phase 1 — 2026-08-05. **Mise à jour de renvois seulement (pas de re-tri).** La revue classe × type est faite (D063) : les mentions « revue à venir » pointent désormais vers [[Regles_Base]] §2.4 (source de vérité unique des intrinsèques) ; §3 recadré en illustration ([Mobilité 1] cas fondateur) ; récapitulatif alphabétique complété ([Mobilité X], [Poursuite] et [Armure 1] intrinsèques). Aucune décision de tri modifiée.*

*Version 0.25 — Phase 1 — 2026-08-08. **[Mur de bouclier] restaurée et refondue (D077).** Nouvelle mécanique conditionnelle : [Protection 1] tant qu'aucune touche subie, perdue définitivement à la première — même patron que [Horde]. Redevient le badge Faction des Orientaux, à la place d'[Armure 1] (D072 caduque).*

*Version 0.24 — Phase 1 — 2026-08-08. **[Horde] refondue (D075).** Ajoute l'entrée en état Faible immédiate dès la première touche (plus seulement à la dernière figurine), coût 2→1. Restriction D032 (jamais la cavalerie) levée pour la Meute de cavaliers wargs (Mordor). Migration Mordor du badge Spéciale vers [Relance 1] — dernière répercussion de D073.*

*Version 0.23 — Phase 1 — 2026-08-08. **Migration Rohan (D074).** [Arme de jet X] devient sans porteur actif — le Rohan migre son badge Faction vers [Férocité] (pivot badges universels, D073). Conservée au socle générique.*

*Version 0.22 — Phase 1 — 2026-08-08. **Pivot transverse « badges universels » (D073).** [Archer en mêlée] devient sans porteur actif — la Compagnie Grise (Gondor) passe au badge Légende plutôt qu'à une règle bespoke par figurine. Badges Élite (+Jamais Faible) et Légende (nouveau) définis dans [[Regles_Base]] §2.2 ; badge Spéciale universel ([Relance 1] pour tous) défini dans [[Regles_Points]] §3.2.*

*Version 0.21 — Phase 1 — 2026-08-08. **P4 — Orientaux (ex-Easterling) re-exprimés** (`02 - Factions/Orientaux.md` v2.0) : miroir mécanique pur de Gondor, Faction=[Armure 1] / Spéciale=[Relance 1]. **[Double Tir] devient sans porteur actif** — ancienne signature de peuple, conservée au glossaire, réutilisable.*

*Version 0.20 — Phase 1 — 2026-08-08. **[Horde] nerfée** (P4, D071) : perd le volet [Inébranlable 1] à pleine santé, coût ramené de 3 à 2. **[Peur X] et [Armure 1] deviennent intrinsèques au type Créature** (toute créature en porte sans supplément, plus une signature à assigner unité par unité) — première application Troll du Mordor, s'étendra au Mûmakil à sa re-expression.*

*Version 0.19 — Phase 1 — 2026-08-08. **[Mercenaire] créée** (P4, D070) : premier badge/règle à coût négatif du projet (−2 brut), badge Faction de Khand. **[Plateforme de tir X] sans porteur actif** : l'Aurige de Khand, seule pièce à l'avoir portée, abandonne le type Chars pour devenir cavalerie standard — règle conservée au glossaire, réutilisable pour un futur char. Identité de Khand reformulée §Signatures (mercenaire + hache lourde, non plus « le char »).*

*Version 0.28 — Phase 1 — 2026-08-16. **Corrections de relecture — revue de finalisation « Verrouillage v1.0 ».** Liens `[[Document de cadrage]]` corrigés en `[[Document_de_cadrage]]` (nom réel du fichier, 2 occurrences). Aucune décision mécanique — pas de numéro D.*

*Version 0.18 — Phase 1 — 2026-08-08. **[Arme de jet X] restaurée au socle générique** (P4, D068) — coupée à P2 faute de porteur en attente, réintégrée à l'occasion de la re-expression du Rohan (Milice lige, porteur d'origine D044). Ajoutée §2 et au récapitulatif alphabétique ; retirée de la liste des coupures §6.*

*Version 0.17 — Phase 1 — 2026-08-08. **Renommage global [Arme Lourde X] → [Relance X]** (P4, D066) : nom plus direct pour la table à 6 joueurs — la relance est l'unique effet de la règle, plus besoin de retenir un nom hérité. Répercuté dans ce document, [[Regles_Points]] et [[Regles_Base]] ; les profils de peuples migreront à leur propre passage P4 (Gondor fait, D067).*

*Historique antérieur (0.7 → 0.14) : reprise du glossaire générique BdVM ; assignations Gondor/Rohan/Khand/Mordor/Easterling/Harad ; règles [Archer en mêlée] (D024), [Déploiement avancé] (D028), [Horde] (D032), [Peur X] (D033), [Mur de bouclier] (D037), [Arme de jet X] (D044), [Plateforme de tir X]/[Howdah] (D045), [Prise de flanc]/[Vigilant] (D047–D050) ; refontes Mûmakil (D054), [Férocité] (D057), [Réception de charge] (D058). Détail dans le [[Document_de_cadrage]] §8.*
