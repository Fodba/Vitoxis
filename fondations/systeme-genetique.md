# Le système génétique V-Cu

> *Le support de l'information génétique de tout Vitoxira — sa structure, son mécanisme de réplication, et le code qui traduit l'information en protéines.*

---

## 1. La vanadine

Le support de l'information génétique sur Vitoxis est un polymère de vanadate. Chaque atome de vanadium adopte une géométrie **octaédrique** (six positions de coordination), toutes occupées :

- **2 positions** : ponts V-O-V vers les vanadiums voisins (la chaîne)
- **1 position** : liaison V=O terminale (oxo, double liaison — signature du vanadium(V))
- **2 positions** : une **base** accrochée par deux points (bidente — voir §2). Le groupement NH₂ et un oxygène du COOH de l'acide aminé forment un cycle chélate à cinq membres sur ce vanadium.
- **1 position** : le second oxygène du COOH de l'acide aminé du vanadium **précédent**, qui ponte les deux vanadiums adjacents (V-O-C-O-V).

La saturation complète des six positions empêche l'eau de se coordonner au vanadium — c'est ce qui rend le squelette résistant à l'hydrolyse en milieu aqueux.

Chaque paire de vanadiums voisins est reliée par un **double pont** : le pont V-O-V du squelette et le pont V-O(COOH)-V de l'acide aminé. Chaque base est ainsi à cheval sur deux vanadiums — pour la retirer, il faut briser deux liaisons sur deux atomes différents.

Les extrémités de la chaîne sont vulnérables : le vanadium terminal n'a qu'un seul pont V-O-V au lieu de deux, laissant une position libre. La chaîne se dégrade par les bouts — analogue aux télomères de l'ADN terrestre.

Le polymère complet — squelette vanadate doublement ponté, portant ses bases bidentes — est la **vanadine**, analogue fonctionnel de l'ADN terrestre.

---

## 2. Les bases

Chaque base est un **acide aminé** à cheval sur deux vanadiums adjacents. Son groupement amine (NH₂) et un oxygène de son groupement carboxylate (COOH) se coordonnent au même vanadium, formant un **cycle chélate à cinq membres** — une géométrie très stable (effet chélate). Le second oxygène du COOH se coordonne au vanadium **suivant**, formant le pont carboxylate.

La **chaîne latérale** de l'acide aminé — le groupement qui varie d'une base à l'autre — reste libre. C'est elle qui coordonne le Cu²⁺ pour les ponts inter-brins et pour l'interaction avec le catalyseur de traduction.

L'alphabet des bases est défini par quatre classes de coordination Cu²⁺. Chaque classe se distingue par la nature chimique de la chaîne latérale et par sa force de donation électronique au Cu²⁺.

| Famille | Chaîne latérale (Cu²⁺) | Force de donation | Acide aminé type |
|---|---|---|---|
| **N-fort** | Imidazole | Forte | Histidine |
| **N-faible** | Amine simple | Faible | Lysine, Ornithine |
| **S** | Thiol | Intermédiaire-forte | Cystéine |
| **O** | Phénol ou hydroxyle | Intermédiaire-faible | Tyrosine, Sérine |

La hiérarchie des forces de donation est : **N-fort > S > O > N-faible**.

La molécule exacte retenue dans chaque classe a été figée par le verrouillage du premier catalyseur de traduction fonctionnel. Plusieurs acides aminés d'une même famille de coordination sont interchangeables sans impact sur le code — la molécule retenue est un accident de l'histoire, la famille est une nécessité chimique.

Bases et acides aminés sont les **mêmes molécules** dans des rôles différents. Accroché à un vanadium du squelette par son COOH et son NH₂, l'acide aminé est une base — sa chaîne latérale code l'information. Libre en solution, le même acide aminé est un monomère pour la synthèse des protéines — sa chaîne latérale détermine la fonction.

---

## 3. Les ponts Cu²⁺ inter-brins

Un ion Cu²⁺ en géométrie plan carré dispose de quatre positions de coordination. Deux positions sont occupées par les bases — une de chaque brin. Deux positions sont occupées par le milieu. Lorsqu'un Cu²⁺ se coordonne simultanément à une base d'un brin et à une base d'un second brin, il forme un **pont Cu²⁺ inter-brins**.

La stabilité du pont dépend de l'équilibre de donation électronique entre les deux bases.

- **Bases complémentaires** : donation totale équilibrée → géométrie plan carré satisfaite → pont stable.
- **Deux bases fortes** : surplus d'électrons → distorsion ou non-formation du pont.
- **Deux bases faibles** : Cu²⁺ sous-coordiné → pont lâche, instable.

Les deux paires complémentaires suivent cet équilibre :

| Paire | Logique |
|---|---|
| **N-fort / N-faible** | Deux azotes, géométries compatibles, forces de donation opposées |
| **S / O** | Soufre et oxygène, natures chimiques différentes, forces complémentaires |

Les deux brins appariés par ces ponts Cu²⁺ s'enroulent l'un autour de l'autre en **double hélice**.

Le coût thermodynamique du mésappariement — la différence d'énergie entre un pont complémentaire et un pont non complémentaire — est le fondement de la haute fidélité de la réplication.

---

## 4. La réplication

### Séparation des brins

Un réducteur externe — H₂S, HS⁻ ou H₂, abondant dans l'environnement hydrothermal — réduit le Cu²⁺ des ponts inter-brins en Cu⁺. Le Cu⁺ a une affinité très faible pour les chaînes latérales des bases : il se détache et repart en solution. Les deux brins se séparent.

### Élongation

Le Cu²⁺ en solution est **labile** — il se coordonne et se détache des chaînes latérales à un rythme rapide (~10⁸ échanges par seconde). Sur un brin matrice séparé, le Cu²⁺ se pose sur une chaîne latérale, repart, se repose ailleurs. Aucune de ces coordinations simples n'est stable.

Un monomère libre (unité vanadate + base bidente) s'approche du brin matrice. Le Cu²⁺ déjà posé sur la chaîne latérale du brin matrice ponte la chaîne latérale complémentaire du monomère. La rigidité géométrique du pont Cu²⁺ en plan carré impose la complémentarité : si les chaînes latérales sont complémentaires, le pont est stable et le monomère est incorporé ; si elles ne le sont pas, le pont est contraint et le monomère repart. Le pont complémentaire est le seul état stable — tout le reste est du bruit cinétique.

### Déclenchement

Le gradient hydrothermal fournit l'alternance nécessaire à la réplication prébiotique. Un pulse réducteur (flux chaud du fond) sépare les brins. Le retour aux conditions ambiantes (océan moins réducteur) rend le Cu²⁺ disponible pour l'élongation. Les premières réplications se produisent dans les niches où ce gradient est cyclique.

### Cohérence avec la fenêtre productive

Le Cu²⁺ libre requis pour l'élongation est soumis à la même contrainte de concentration que toute la chimie V-Cu. En dessous du seuil : ponts insuffisants, élongation impossible. Au-dessus : chimie de Fenton, destruction radicalaire des brins en cours de construction. La réplication s'inscrit dans la fenêtre productive — elle y est subordonnée.

---

## 5. La variation

L'étoile Viridan (F8V) impose un flux UV-B 2–3 fois supérieur à celui du Soleil, sans filtre (atmosphère anoxique, pas d'ozone). Les UV oxydent les états de valence du vanadium, photodissocient les liaisons V-O-base, ou substituent une base par un fragment organique différent. La variation est à dominante extrinsèque et photochimique.

---

## 5b. Les extrémités

Le vanadium terminal d'une chaîne de vanadine n'a qu'un seul pont V-O-V au lieu de deux — une position de coordination reste libre. L'eau peut s'y coordonner et amorcer l'hydrolyse. La chaîne se dégrade par les bouts ; le milieu, doublement ponté et saturé, résiste.

Ce mécanisme est analogue à celui de l'ADN terrestre, dont les extrémités sont les points les plus vulnérables à la dégradation par les nucléases (d'où les télomères). La pression sélective pour des protéines de protection des extrémités est immédiate dès l'apparition de la traduction.

---

## 6. La traduction

### Le catalyseur

Dans les vésicules prébiotiques, les polymères de vanadine ne sont pas tous linéaires. Certains — les **brins linéaires** — portent une séquence de bases exposées et lisibles : ce sont les réplicateurs décrits en §4. D'autres, plus courts, se replient sur eux-mêmes : leurs bases forment des ponts Cu²⁺ intra-brin (même complémentarité que les ponts inter-brins), produisant des structures tridimensionnelles stables.

Le **catalyseur** est un polymère de vanadine replié dont la structure tridimensionnelle positionne des acides aminés et catalyse la formation de liaisons peptidiques entre eux. Il se fixe sur un brin linéaire — la **matrice** — par des ponts Cu²⁺ entre ses bases de surface et celles du brin. Cette fixation le positionne le long du brin, base après base.

### Deux Cu²⁺, deux fonctions

Le Cu²⁺ du **brin matrice** sélectionne l'acide aminé. Au niveau de chaque base (ou groupe de bases), un Cu²⁺ ponte la base et la chaîne latérale coordinante de l'acide aminé — le même type d'interaction que les ponts inter-brins, mais entre une base et un acide aminé.

Le Cu²⁺ du **catalyseur replié** catalyse la liaison peptidique. Il agit comme acide de Lewis, activant la réaction entre acides aminés adjacents positionnés le long du brin matrice.

### L'énergie

Les **thioesters** — des acides aminés liés au soufre par une liaison riche en énergie — sont la monnaie énergétique universelle de la biochimie V-Cu. Ils se forment spontanément dans l'environnement hydrothermal riche en H₂S.

Pour la traduction, ils fournissent l'énergie nécessaire à la formation de la liaison peptidique — thermodynamiquement défavorable dans l'eau. La rupture du thioester pousse la réaction dans le sens de la synthèse. Ce rôle n'est pas limité au catalyseur : les thioesters sont l'équivalent fonctionnel de l'ATP terrestre. Ils alimentent toute réaction nécessitant un apport d'énergie — biosynthèse, transport actif à travers les membranes, et toute transformation cellulaire endergonique.

---

## 7. Le code génétique

### Le profil d'affinité composite

Le lien entre un codon et l'acide aminé qu'il recrute est dicté par l'affinité chimique du Cu²⁺ pour les chaînes latérales — une nécessité thermodynamique. Chaque codon fonctionne comme un tout : c'est la combinaison des bases dans le site actif du catalyseur, interagissant avec le réseau de Cu²⁺ du site, qui crée un **profil d'affinité composite**. Ce profil attire préférentiellement un acide aminé spécifique.

Deux codons dont les profils composites convergent recrutent le même acide aminé — la dégénérescence du code émerge naturellement.

Ce déterminisme chimique a une conséquence : toute biosphère fondée sur la même chimie V-Cu convergerait vers le même code génétique.

### La trajectoire singlet → doublet → triplet

L'enrichissement du code passe par l'élargissement du site actif du catalyseur.

**Catalyseur à singlet.** Le site actif accueille une base et contient un Cu²⁺. Le champ de ligands est quasi-additif — suffisant pour discriminer quatre familles. Quatre familles d'acides aminés, un répertoire protéique limité.

**Catalyseur à doublet.** Par mutation, le site actif s'élargit pour accueillir deux bases simultanément. Le site contient ~2 Cu²⁺ interconnectés. Les effets coopératifs entre centres métalliques rendent le profil d'affinité non-additif — la combinaison de deux bases crée un profil qui attire des acides aminés différents de ceux associés à chaque base seule. Le répertoire s'élargit à ~8-12 acides aminés.

**Catalyseur à triplet.** Le site actif accueille trois bases simultanément, avec 2-4 Cu²⁺ interconnectés. Le répertoire atteint ~12-16+ acides aminés. Au-delà du triplet, le gain de diversité supplémentaire ne compense plus le coût. Le système se fige au triplet. Quatre bases en triplets : 4³ = 64 codons possibles.

Le passage d'un stade au suivant est un bottleneck évolutif. Le changement du site actif modifie les assignations codon/acide aminé — les protéines produites sont différentes. La plupart des lignées mutantes produisent des protéines non fonctionnelles et meurent. Les rares qui produisent quelque chose d'utile avec le nouveau code sont sélectionnées. La sélection porte sur le produit (les protéines), pas sur l'outil (le catalyseur).

### La co-évolution catalyseur/code/protéines

La complexification du site actif est elle-même le produit de protéines meilleures, produites par un code plus riche. Le catalyseur produit des protéines meilleures → ces protéines deviennent les composants du catalyseur suivant → le catalyseur produit des protéines encore meilleures.

### L'organisation en loci

L'information portée par un brin de vanadine est organisée en **loci** — des segments fonctionnels distincts, chacun codant une ou plusieurs protéines. Le locus le plus contraignant est le **locus VX-VG** : les gènes codant la VX et la VG y sont adjacents, transcrits comme une unité fonctionnelle. L'interface de liaison est stabilisée par un **pont métallique V-Cu/Cu** — le cofacteur V-Cu de la VX et le Cu de la VG se retrouvent en proximité directe dans le complexe verrouillé. Toute mutation de la VX qui modifie la géométrie de ce pont exerce une pression de sélection immédiate sur le gène de la VG pour une mutation compensatoire. Un organisme dont la VG ne suit pas la dérive de sa VX meurt par auto-intoxication — les deux protéines co-évoluent monomère par monomère.

---

## 8. Le pool d'acides aminés

### Les acides aminés coordinants

Le pool de candidats est défini par deux critères : présence abiotique dans l'océan primitif de Vitoxis (chimie hydrothermale, H₂S, HCN, Cu²⁺, V) et chaîne latérale coordinante Cu²⁺. Les candidats se répartissent dans les quatre familles de coordination.

| Famille | Candidats | Spécificité Vitoxis |
|---|---|---|
| **S** (thiol, thioéther) | Cystéine, homocystéine, pénicillamine, méthionine | Favorisée par H₂S abondant |
| **O** (hydroxyle, carboxylate) | Sérine, homosérine, thréonine, aspartate, glutamate, acide 2-aminoadipique | Chimie prébiotique classique |
| **N-fort** (hétérocycles azotés) | Histidine, β-(pyridyl)-alanine | Chimie HCN nécessaire |
| **N-faible** (amine terminale) | Acide 2,3-diaminopropanoïque, acide 2,4-diaminobutyrique, ornithine, lysine | Chaînes de longueur croissante |

Pool brut : ~16-18 candidats. Le nombre exact d'acides aminés codés reste ouvert — il dépend du nombre de profils composites réellement distincts que les 64 triplets génèrent.

### Les acides aminés hydrophobes

Les acides aminés hydrophobes — dont la chaîne latérale ne coordonne pas le Cu²⁺ — ne sont pas accessibles au recrutement direct par le site actif. Leur incorporation passe par l'apparition d'**adaptateurs** : de courts fragments de vanadine simple brin portant un anticodon d'un côté et un acide aminé de l'autre. L'appariement codon/anticodon utilise les ponts Cu²⁺. La fixation de l'acide aminé sur l'adaptateur est assurée par une **enzyme de chargement** qui reconnaît l'acide aminé par sa forme globale — pas par coordination Cu²⁺.

Ce recrutement répond à une pression sur les protéines membranaires. Les protéines qui s'insèrent dans les membranes lipidiques nécessitent des segments hydrophobes. Le segment de pénétration membranaire de la VX — qui permet à la VX de traverser activement les membranes étrangères — n'apparaît qu'à partir du moment où les acides aminés hydrophobes sont disponibles dans l'alphabet.

La trajectoire complète :
1. **Stade primitif** — sélection directe par Cu²⁺ → acides aminés coordinants uniquement → premiers chélateurs Cu²⁺ (ancêtres de la VG).
2. **Stade intermédiaire** — réseau Cu²⁺ élargi dans le site actif → plus d'acides aminés coordinants → protéines fonctionnellement variées.
3. **Stade évolué** — adaptateurs + enzymes de chargement → recrutement des acides aminés hydrophobes → protéines membranaires, VX avec segment de pénétration.

Le stade 3 ajoute une couche par-dessus les stades précédents sans les casser.

