# Batailles de la Terre du Milieu — Synthèse des réflexions pour la V2

> **Date :** 27 octobre 2026 — révision 3 du 29 novembre 2026 (rév. 2 : synthèse ChatGPT confrontée au D-log et au livret de référence ; rév. 3 : livret Factions tranché, bannières de régiment, section 10 bis)
> **Statut :** note de cadrage et d'idéation, **pas** un règlement validé.
> **Référence :** règles *BdTdM* v0.15, livret de référence et `Document_de_cadrage.md` (dépôt `bananamanu/botr`).

**Légende des statuts**

- **[Décidé]** : choix d'Emmanuel exprimé ; à consigner dans le D-log s'il n'y figure pas encore.
- **[Acquis v0.15]** : règle déjà tranchée, avec sa référence D quand elle existe.
- **[Proposition]** : piste de conception, non validée.
- **[Ouvert]** : question à trancher.

---

## 1. Contexte et objectifs

Le jeu a fait l'objet de **cinq playtests solo** et **d'une partie à deux joueurs arbitrée par l'auteur**. La v0.15 a été pensée pour la **démonstration en convention**, avec une prise en main très rapide. Cette accessibilité reste un objectif majeur de la V2.

La partie de convention du 30 octobre est probablement annulée. La V2 n'est donc soumise à aucune échéance externe.

Quatre chantiers sont identifiés (le quatrième ajouté le 27/10) :

1. **Identité des peuples et nouveaux peuples** (Isengard, Elfes, Nains…).
2. **Sièges et fortifications** (Fort-le-Cor / Gouffre de Helm, Osgiliath, Minas Tirith).
3. **Mode Solo** par cartes d'activation, sans IA simulant un joueur.
4. **Deck de commandement par camp et cartes de héros** (nouveau).

À cela s'ajoute un volet **production matérielle** (tokens, deck), traité en section 10, et une piste de **bannières de régiment imprimées en 3D**, traitée en section 10 bis.

**Intention directrice :** enrichir la profondeur tactique et l'identité tolkienienne **sans perdre la fluidité de la v0.15**.

## 2. Identification des unités : problème résolu

Lors d'un playtest du Pelennor, des joueurs peu familiers des figurines peinaient à reconnaître les unités d'armées cosmopolites à partir d'un roster global. **Les badges de classe/type ont résolu ce problème.** Il ne faut pas le rouvrir.

**Problème restant :** l'**uniformité tactique**. Les troupes des différents peuples se ressemblent trop mécaniquement. La V2 doit corriger cela en conservant les badges.

## 3. Socle v0.15 à préserver

Les formulations ci-dessous corrigent la première synthèse là où elle divergeait des règles.

- **Formats :** Escarmouche 10 × 7, Normal 13 × 9, Épique 17 × 13.
- **Commandement :** cartes de Section et cartes Tactique. La main compte 4 cartes plus 1 par Général en jeu, dans tous les formats (D147). **Les deux camps piochent aujourd'hui dans le même deck.** En Épique, un râtelier de 3 cartes visibles est commun aux deux camps. On y joue jusqu'à 2 cartes de section (une au plus de la main, une au plus du râtelier) ou une seule Tactique. Les Généraux ne sont pas limités en nombre en Épique.
- **Classes :** légère / standard / lourde = 🟢2 / 🔵3 / 🔴4 dés. La classe est distincte du mode de combat.
- **Mécanismes transversaux :** [Protection] (sans valeur, ignore 1 touche), [Inébranlable] (sources cumulables, D171), [Poursuite] (D166), [Mobilité] (D163), riposte (D170), avance (mêlée seulement, D167), retraite bloquée (D168-D169), plafond de 6 dés par attaque (D134), plafonds de terrain à 2 dés avant modificateurs (D160).
- **[Armure] :** mécanisme **réservé aux créatures** (Mûmakil, Troll, Roi-Sorcier), 1d6 par touche reçue. Ce n'est **pas** un attribut de la classe lourde.
- **Leaders et Généraux :** un Leader mène n'importe quelle unité de son peuple (D178). Une unité ne peut avoir qu'un Leader (D173). Un Général éliminé entraîne une défausse immédiate (D174).
- **Pouvoir :** réserve commune par camp, alimentée par les faces Pouvoir et par 2 points en fin de tour. Elle se dépense pour des activations supplémentaires, au plus 2 unités par joueur et par tour. **Sans plafond de réserve, par choix** (D133).
- **Victoire :** points par déroute et par objectifs, score fixé par le scénario (D155).
- **Vocabulaire :** « peuple » pour Rohan, Gondor… ; « Faction » est **réservé au badge** ; « activation », jamais « ordre ».

**[Décidé]** Conserver cette architecture et réutiliser au maximum les mécanismes existants.

## 4. Évaluation de la v0.15

### Points forts

Lisibilité des classes et des modes ; Pouvoir (amortit les mauvaises mains, crée des arbitrages) ; dimension héroïque des Leaders et Généraux ; format Épique et râtelier ; potentiel d'extension.

### Hypothèses à vérifier en playtest, avec leur statut réel

| # | Hypothèse | Statut |
|---|---|---|
| 1 | Accumulation de Pouvoir | « Sans plafond » est une décision (D133). Ne la rouvrir que sur constat en partie. Les cartes de héros (section 9) pourraient offrir un débouché, à condition d'être achetées en Pouvoir, ce qui n'est pas l'option retenue. |
| 2 | Tireurs au contact | Partir de [Archer en mêlée] (livret de référence) avant d'inventer une pénalité. |
| 3 | Cavalerie et [Poursuite] | À surveiller, règle conservée. |
| 4 | [Armure] et Leaders | **Mal posée** dans la première synthèse : [Armure] ne concerne que les créatures. Vérifier seulement l'interaction Couronne/Leader sur le jet d'[Armure]. |
| 5 | Poids des Leaders | À mesurer avant de modifier. |
| 6 | Retraites et ripostes | **Acquis** (D168-D171). Reste ouvert : les retraites contre ou à travers les fortifications (chantier B). |
| 7 | Conditions de victoire | Le cadre générique gère déjà les objectifs. Le levier se trouve dans l'écriture des scénarios, pas dans les règles. |

**Limite :** cette évaluation repose sur les règles, pas sur une analyse chiffrée des six parties.

## 5. Chantier A — Identité des peuples

### Orientation de l'auteur

- **2 à 3 unités de base par peuple.**
- **Une règle de peuple** courte, si possible.
- **Des unités spéciales** identifiées par des badges appropriés.
- **Badges de classe/type conservés.**

**Principe :** simplicité des règles ≠ uniformité des unités. Une règle de peuple doit créer un **choix tactique**, pas un bonus passif.

### [Ouvert] Quel véhicule pour l'identité d'un peuple ?

La première synthèse proposait d'ajouter un niveau « règle de faction ». Or la v0.15 possède déjà un véhicule : le **badge Faction**, outil optionnel et ciblé ([Mercenaire], [Discipline de cohorte], [Poison]…). Trois voies, non exclusives :

1. **Enrichir le badge Faction** existant (aucun nouveau concept).
2. **Ajouter une règle de peuple** commune à toutes les unités du peuple (nouveau niveau, plus visible).
3. **Porter l'identité par les cartes de héros** (chantier D) : décisions ponctuelles plutôt que bonus permanents, ce qui permettrait d'alléger les deux autres niveaux.

### Pistes de peuples [Proposition]

À reprendre **à partir du texte de Tolkien et de la collection de figurines**. Corrections déjà relevées par rapport à la première synthèse :

- Pas d'« archers montés » au Rohan, qui ne relèvent pas du texte.
- Les cavaliers de loups appartiennent à l'Isengard et aux Monts Brumeux, pas au Mordor.
- Les peuples existants (Harad, Khand, Orientaux) font aussi partie du chantier : leur différenciation compte autant que l'ajout de peuples nouveaux.

| Peuple | Identité tactique envisagée |
|---|---|
| Gondor | Discipline, défense, tenue d'objectifs |
| Rohan | Mobilité, charge, exploitation des retraites |
| Mordor | Masse, pression, opportunisme |
| Isengard | Cohésion offensive, rupture des lignes |
| Elfes | Précision, mobilité, contrôle du terrain |
| Nains | Ténacité, résistance aux retraites |
| Harad, Khand, Orientaux | À définir |

### Exemples de règles à tester [Proposition]

- **Rohan — Charge :** +1 dé à une cavalerie ayant parcouru au moins 2 hexagones avant d'attaquer. À croiser avec [Poursuite].
- **Nains — Tenir la ligne :** éviter tout suivi « jusqu'à la prochaine activation ».
- **Isengard — Percer** ; **Elfes — Harceler**.

### Deux niveaux de composition, un seul règlement

Initiation : peu de profils, peu d'unités spéciales. Jeu complet : davantage de profils, de Leaders et de scénarios. Ce sont les mêmes règles.

## 6. Chantier B — Sièges et fortifications

### Choix de l'auteur

**[Décidé]** Les fortifications occupent des **hexagones de terrain**. Le décor 3D en est la représentation physique ; **c'est l'hexagone qui porte la règle**.

### Mécanismes existants réutilisables [Proposition]

Une bonne part du module peut se résumer à de **nouveaux types d'hexagones** plutôt qu'à un sous-système :

| Besoin | Mécanisme existant |
|---|---|
| Attaque à l'échelle limitée | Plafond de terrain à 2 dés, comme le gué (D160-D161) |
| Rempart surélevé | Règle de ligne de vue de la colline (D162) |
| Défense derrière un mur | [Protection] |
| Recul contre un mur | Retraite bloquée (D168-D169), à compléter |

**Conséquence sur la question 3D :** un plateau **à un seul niveau** avec décors posés suffit. Le relief reste visuel, et la hauteur est traitée par la règle de colline.

### Éléments à concevoir

Muraille (infranchissable sans moyen de franchissement) / rempart (occupable) ; tour ; porte (points de structure) ; brèche (hexagone infranchissable qui devient praticable) ; échelles, bélier, machines de siège (sans sous-système détaillé) ; décors interchangeables (mur → brèche, porte → porte défoncée).

### Batailles en plusieurs actes

L'inspiration *Battles of Westeros* (bataille de la Néra) consiste à enchaîner les actes, faire évoluer les objectifs et conserver l'état des fortifications d'un acte à l'autre. Il ne faut pas en importer le système de commandement.

**[Proposition] Pelennor en deux actes.** Chez Tolkien, le siège de Minas Tirith et la bataille du Pelennor forment **une seule bataille** : Grond et la porte, puis l'arrivée des Rohirrim au chant du coq. Le scénario Pelennor existant pourrait devenir l'acte II, ce qui ferait de Minas Tirith un prolongement direct plutôt qu'un horizon lointain.

### Ordre de difficulté envisagé

1. Gouffre de Helm (Isengard contre Rohan), banc d'essai.
2. Osgiliath (ruines, ponts, combat urbain).
3. Minas Tirith, éventuellement fusionné avec le Pelennor en deux actes.

## 7. Chantier C — Mode Solo

### Principe de l'auteur

**[Décidé]** Pas d'IA simulant un joueur. Inspiration Mike Lambo et activation par cartes façon *Zombicide*. Le Général adverse fixe le nombre de cartes d'activation ; chaque famille d'unités suit un comportement court. L'incertitude vient des cartes, pas d'une IA.

### Architecture

Général (rythme) → paquet d'activation (qui agit) → comportement (mouvement, cible, attaque).

**[Ouvert]** Activation individuelle, collective ou mixte. L'assistant préfère le mixte, avec des actions collectives rares.

### Comportements réutilisables [Proposition]

Achever (Orques), Harceler (Elfes), Charger (Rohirrim), Tenir (Gondor), Percer (Uruk-hai), Tenir la ligne (Nains). Il s'agit de quelques comportements partagés, pas d'une IA par profil.

### Points difficiles

Sélection de l'unité activée sans arbitrage du joueur ; cible attaquable avant cible prioritaire ; une activation par unité et par tour ; activation des réserves ; Pouvoir de l'automate (piste : pas de réserve, les cartes remplacent les achats) ; tour automatisé de moins d'une minute hors combats.

**Réserve :** un automate ne valide pas l'équilibrage entre humains.

### Premier prototype [Proposition]

Format Normal, 6 à 8 unités, Général à 3, 12 à 18 cartes, trois comportements (Achever, Tenir, Charger), scénario existant sans siège.

## 8. Articulation entre les chantiers

- **A → B :** l'Isengard prépare le Gouffre de Helm.
- **A → C :** les doctrines de peuple inspirent les comportements Solo.
- **A ↔ D :** les cartes de héros peuvent porter une partie de l'identité des peuples.
- **B → C :** les assauts donnent à l'automate des objectifs simples (porte, échelles, brèche).
- **C → développement :** multiplier les essais sans remplacer les tests entre humains.

La règle de peuple (options d'un joueur) et le comportement Solo (résolution automatique) doivent rester cohérents sans être interchangeables.

## 9. Chantier D — Deck par camp et cartes de héros (nouveau)

### Modèle d'inspiration : *Star Wars : La Bataille de Hoth* (Days of Wonder, 2025)

Chaque camp y a **son propre deck** de 16 cartes de commandement. En option, chaque joueur choisit un leader parmi trois (Luke, Leia, Han ou Vador, Veers, Piett) et **ajoute ses 3 cartes** à son deck avant de mélanger.

### Décision

**[Décidé — 27/10]** **Architecture A : un deck par camp, dans lequel on mélange les cartes de héros.** Cela rouvre la décision V1 « cartes de commandement par faction : hors périmètre ». À consigner dans le D-log.

Options écartées :
- B, un deck par joueur : rupture du modèle Épique, six decks à préparer.
- C, des cartes de héros achetées en Pouvoir : elle reste la piste du « deck de pouvoirs » prévue en extension, indépendante de ce choix.

### Conséquence structurelle

Aujourd'hui, **les deux camps piochent dans le même deck**. Le passage à un deck par camp touche la pioche, la défausse, les cartes qui remélangent (« mélangez la défausse avec la pioche ») et surtout le **râtelier Épique**, actuellement commun et alimenté par la pioche unique.

### [Ouvert] Problème du râtelier Épique

Que faire si une carte de héros propre à un camp arrive au râtelier ? Et, plus largement, quel deck alimente un râtelier commun ? Options :

- **R1. Un râtelier par camp.** Chaque camp a son râtelier (3 cartes, ou 2), alimenté par son propre deck. Le problème disparaît, et les cartes de héros du râtelier sont jouables normalement. Inconvénient : on perd la tension d'un râtelier partagé, où l'on prend une carte pour la refuser à l'adversaire. Avec des decks séparés, cette tension avait de toute façon moins de sens.
- **R2. Râtelier commun + filtre.** Une carte prise au râtelier est remplacée depuis le deck **du camp qui l'a prise**. Une carte de héros retournée pour le râtelier n'y est **jamais posée** : elle repart sous le deck de son camp et l'on retourne la suivante. Une phrase de règle, sur le modèle de « Râtelier entièrement Tactique ». Les cartes de héros ne s'obtiennent alors qu'en main.
- **R3. Râtelier alimenté par un deck neutre.** Les mains piochent dans le deck de chaque camp (cartes de héros comprises) ; le râtelier est alimenté par un troisième deck commun, sans aucune carte de héros (le deck BattleLore V1 actuel, par exemple). Pas d'exception de règle, mais un deck de plus à gérer.

**Note de l'assistant :** R2 est l'option la plus légère en règles et la plus proche de l'existant. R1 est la plus propre conceptuellement si l'on accepte un râtelier par camp. R3 est la plus lourde matériellement.

### Autres questions ouvertes

1. **Lien avec la figurine :** une carte de héros n'est jouable que si son héros est en jeu ; sinon, on la défausse et on pioche (proposition).
2. **Rattachement :** aux Leaders, aux Généraux, ou à une notion de « héros nommé » ? Les Généraux existent dans tous les formats et ne sont pas limités en nombre en Épique ; les deux rattachements sont donc possibles.
3. **Nombre de héros par camp en Épique :** Hoth en prévoit un par joueur. À 3 joueurs par camp, faut-il un héros par joueur (3 × 3 cartes) ou par camp ?
4. **Composition et taille de chaque deck de camp** (aujourd'hui 42 cartes de section et 18 Tactiques partagées), proportion de cartes de héros, decks de camp symétriques ou propres à chaque camp.
5. **Fidélité :** noms et effets des cartes tirés du texte de Tolkien (charge de Théoden, Imrahil, terreur du Roi-Sorcier…).
6. **Compatibilité Solo :** l'automate pioche-t-il des cartes de héros ?

## 10. Production matérielle

**[Décidé]** **Une seule commande Azao Games, après de nombreux playtests.** D'ici là, jetons et cartes provisoires imprimés maison.

À prévoir dans cette commande :

- **Tokens manquants v0.15 :** points de vie, Empoisonnée, position défensive (*[Ouvert] : mécanisme existant sans jeton, ou nouveauté V2 ?*).
- **Tokens d'identité des unités spéciales** (chantier A).
- **Tokens V2** éventuels : marqueurs de siège (porte endommagée, échelle…), jetons propres aux nouveaux peuples.
- **Deck de commandement propre**, qui remplacera les cartes BattleLore V1, une fois l'architecture du chantier D stabilisée : decks de camp et cartes de héros.

Rappel : taille minimale de 20 mm chez Azao ; conserver le système de token universel couleur + symbole.

Les bannières de régiment (section 10 bis) relèvent d'un autre prestataire et d'une autre filière (impression 3D résine) : elles ne font pas partie de la commande Azao. Si elles sont adoptées, le jeton classe/mode disparaît de cette commande.

## 10 bis. Bannières de régiment imprimées en 3D (nouveau, 28/10 → 25/11)

### Idée

BattleLore V1 signale classe et type par des bannières et des fanions fixés au socle. BdTdM a remplacé ce système par un jeton classe/mode, qui fait le même travail mais est moins pratique à la table. Les figurines étant regroupées sur des plateaux de mouvement en MDF de 4 mm (60 × 60 mm pour 4 fantassins, 3 cavaliers par plateau de cavalerie), l'idée est de revenir aux bannières : une pièce imprimée en résine, piquée dans un trou percé au foret de 2 mm dans le plateau.

**Statut : [Proposition], en cours de prototypage.** Rien n'est adopté tant que les prototypes n'ont pas été jugés en main.

### Principe retenu pour les prototypes

- **Le mode est porté par le relief** : symbole Mêlée (épées croisées) ou Distance (arc) en relief de 0,6 mm sur les deux faces du drapeau, lisible par les deux camps. Plus d'autocollants.
- **La classe est portée par la couleur** : peinture du drapeau en vert, bleu ou rouge, avec un brossage à sec clair sur le relief. Un même modèle sert donc à toutes les classes.
- **Deux formes** : bannière à mât centré pour l'infanterie, fanion de lance pour la cavalerie. Quatre modèles en tout (forme × mode).
- **Fixation commune** : tenon Ø 1,9 × 3,5 mm, collerette posée sur le plateau, trou au milieu du bord arrière du plateau, à environ 3 mm du bord.

### Modèles produits (STL, paramétriques)

| Modèle | Hauteur hors socle | Description |
|---|---|---|
| `banniere_melee` / `banniere_distance` (v1) | 58 mm | Mât centré, drapeau plat 18 × 27 mm, pointe en bas, ourlet et symbole en relief |
| `fanion_melee` / `fanion_distance` (v1) | 75 mm | Fanion à queue d'aronde 28 × 17 mm, fixé sur le côté du mât, fer de lance |
| `banniere_v2_melee` / `banniere_v2_distance` (essai) | 60 mm | Tissu ondulé, bas à trois pointes, tissu enroulé sur la traverse, cordelières à glands, fer en feuille, bagues sur le mât |

Les fichiers STL sont rangés dans le vault : `04 - Composants/Bannières/STL/v1/` pour la v1, `04 - Composants/Bannières/STL/v2-essai/` pour l'essai v2.

Une visionneuse 3D privée montre les six modèles sur un plateau de 60 mm à côté de figurines d'échelle. Points de vigilance : fentes de l'icône Mêlée et corde de l'arc proches de la limite d'impression (corde épaissie à environ 0,6 mm) ; cordelières de la v2 fragiles (Ø 0,9 mm sur 7 mm).

### Devis (18/11)

| | Arakis Miniatures | MyFigouz3D |
|---|---|---|
| 4 prototypes | 10 €, port inclus | 30,95 € (dont 23,26 € de préparation des supports) |
| Série de 100 (25 de chaque) | 60 €, port inclus | 86,90 € après les prototypes (110,15 € seule) |
| Résine | ABS-like 2.0, un peu souple | « Haute Qualité 14K », type non précisé |
| Fichiers modifiés après prototypes | rien de signalé | préparation facturée à nouveau |

**Recommandation de l'assistant :** Arakis, pour le prix, la résine adaptée aux mâts fins et l'absence de frais en cas de retouche. Commande des prototypes non confirmée à ce jour.

### Pistes si le rendu déçoit

Modèle de bannière du commerce (MyMiniFactory, Cults3D, moins de 5 €) avec greffe du tenon et du symbole, sous réserve de la licence ; ou sculpteur 3D sur commande (environ 50 à 200 €), avec les STL actuels comme cahier des charges ; éventuellement une bannière par peuple en V2.

### Ce qu'il faudra décider (entrée D le moment venu)

- Adopter ou non les bannières, après jugement des prototypes. Si oui, entrée D : la bannière remplace le jeton classe/mode comme rappel en jeu ; D152 (type, classe et mode lus au profil, le jeton les rappelle) reste vrai sur le fond, seul le support du rappel change. Mettre à jour les livrets qui mentionnent le jeton.
- Choisir v1 ou v2 pour la bannière d'infanterie ; décider si le fanion reçoit le même traitement.
- Fixer la répartition de la série d'après le recensement réel des unités (infanterie / cavalerie, mêlée / distance), au lieu du 25/25/25/25 provisoire, avec une marge pour la casse et les nouveaux peuples.
- Leader et badge Faction : garder les jetons, ou prévoir un second emplacement sur le plateau.


## 11. Livret Factions v0.15 : mise en page

La tâche Todoist de mise en page du livret Factions ne sera pas tenue, et le chantier A va modifier les profils.

**[Décidé — 28/10]** La mise en page Scribus du livret Factions v0.15 est abandonnée (tâche P14d.1 et ses sous-tâches supprimées). Le gabarit de fiche d'unité existe déjà. `Livret_Factions.md` v0.3 et son ODT (vérifié le 26/10) sont figés comme référence v0.15, coquille « fief » → « fiefs » à corriger. La mise en page reprendra en V2, sur les profils refondus.

## 12. Feuille de route [Proposition, non approuvée]

**Phase 0 — Solder la dette documentaire** : entrées D des décisions du 27 et du 28/10, synthèse rév. 3 versée au dépôt.

**En parallèle — Bannières de régiment** : prototypes, jugement en main, puis décision (section 10 bis).

**Phase 1 — Identité des peuples et architecture du deck**
- Gabarit commun : unités de base, véhicule d'identité (section 5), unités spéciales.
- Trancher le râtelier (R1, R2 ou R3) et le rattachement des cartes de héros.
- Premier jeu de cartes de héros pour un ou deux peuples, imprimé maison.

**Phase 2 — Isengard**, testé contre le Rohan sans siège.

**Phase 3 — Module Siège et Gouffre de Helm**, scénario asymétrique testé à deux joueurs.

**Phase 4 — Prototype Solo**, lançable tôt en parallèle comme outil de test.

**Phase 5 — Elfes, Nains, Osgiliath, Minas Tirith / Pelennor en deux actes.**

**Phase finale — Commande Azao unique** (tokens et deck), après les playtests.

**Piste éditoriale :** un livret de règles générales stable et léger, avec des modules séparés (« Sièges et fortifications », « Jeu en solitaire », éventuellement « Héros et decks de camp »). Une extension « Les Deux Tours » (Isengard, Gouffre de Helm) a été évoquée, sans décision.

## 13. Questions ouvertes

1. **Véhicule de l'identité :** badge Faction enrichi, règle de peuple, cartes de héros, ou combinaison ?
2. **Rosters :** profils et figurines réellement disponibles par peuple ; profils v0.15 conservés.
3. **Badges :** suffisent-ils pour les unités spéciales ?
4. **Sièges :** confirmer le plateau à un seul niveau ; traitement exact des remparts, échelles, portes, brèches et retraites.
5. **Solo :** activation individuelle, collective ou mixte ; sélection sans arbitrage ; nombre de cartes selon le Général.
6. **Râtelier Épique avec decks de camp :** R1, R2 ou R3.
7. **Cartes de héros :** rattachement (Leader ou Général), nombre par camp en Épique, condition de présence de la figurine, taille des decks.
8. **Token « position défensive » :** mécanisme existant ou nouveau ?
9. **Bannières de régiment :** adoption, v1 ou v2, répartition de la série, sort des jetons Leader et Faction (section 10 bis).
10. **Équilibrage :** que montrent précisément les six parties sur le Pouvoir, les Leaders, la cavalerie et les tireurs ?
11. **Périmètre minimal** d'une V2 publiable.

## 14. Principes directeurs

1. **Ne pas repartir de zéro** : la v0.15 est testée et consolidée.
2. **Préserver l'accessibilité convention** : lisible à la table sans aide-mémoire.
3. **Ne pas rouvrir l'identification** : les badges fonctionnent ; le problème est l'uniformité tactique.
4. **Une identité par peuple**, portée par le moins de règles possible.
5. **Décisions tactiques plutôt que bonus passifs.**
6. **Réutiliser les mécanismes existants** et confronter chaque idée au D-log avant de l'adopter.
7. **Les sièges comme composante forte de l'identité Tolkien**, sur des hexagones qui portent la règle.
8. **Pas d'IA simulant un joueur en Solo.**
9. **Respecter le vocabulaire établi** : peuple, Faction (badge), activation, riposte, Pouvoir.
10. **Séparer idées, règles expérimentales et décisions validées** ; tester chaque sous-système isolément.
11. **Une seule production matérielle**, après stabilisation.

---

### Résumé opérationnel

> La V2 de *BdTdM* part de la v0.15 (cinq playtests solo, une partie arbitrée). Quatre chantiers : (A) l'identité tactique des peuples et de nouveaux peuples, sans rouvrir l'identification résolue par les badges ; (B) des sièges sur hexagones compatibles 3D, d'abord le Gouffre de Helm, avec un Pelennor en deux actes envisageable ; (C) un Solo par cartes d'activation sans IA ; (D) **un deck de commandement par camp avec cartes de héros mélangées, sur le modèle de *La Bataille de Hoth* (décidé le 27/10)**. Ce dernier choix impose de résoudre le **râtelier Épique** (options R1, R2, R3). La production Azao (tokens et deck) se fera **en une seule commande, après les playtests**. La mise en page du livret Factions v0.15 est abandonnée (référence figée, refonte en V2). Des **bannières de régiment en résine** (symbole de mode en relief, classe par la couleur) sont en prototypage pour remplacer le jeton classe/mode, avec Arakis Miniatures pressenti (section 10 bis). Toujours confronter les propositions au D-log et distinguer propositions et décisions.
