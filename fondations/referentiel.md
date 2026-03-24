# Référentiel technique — Fondations

> *Document de référence. Paramètres, seuils, valeurs et tables formelles pour la biochimie VX-VG et le système Viridora. Pas de développement causal — celui-ci se trouve dans les documents narratifs. Ce document est conçu pour la consultation, pas la lecture.*

---

## La Vitoxine (VX)

**Nature** : protéine métallo-organique à haute masse moléculaire. Deux régions fonctionnelles :
- Région toxique : ultra-conservée entre tous les variants. Séquestre irréversiblement le Cu²⁺ des structures cellulaires (ponts Cu²⁺ inter-brins du génome, catalyseur de traduction, cofacteurs enzymatiques). Porte un segment de pénétration membranaire permettant à la VX libre de traverser activement les membranes lipidiques. Universellement létale pour toute cellule vivante sans VG appairée.
- Région de surface : variable entre variants. Porte le réseau chromophorique V-Cu. Interface de reconnaissance par la VG.

**Cofacteur** : vanadium (V) en coordination avec le réseau cuivre de surface.

**Propriétés optiques (passive)** :
- Absorption : 380–490 nm
- Émission ambre : 500–650 nm (intensité et teinte variables selon le variant)
- Halo UV : présent tant que la VX est structurellement intacte (vivant et mort)

**Stabilité relative** : plus stable que la VG. Dénature après la VG en conditions post-mortem. Fondement du verrou temporel.

**Dégradation** — trois mécanismes indépendants :

| Mécanisme | Conditions optimales | Conditions nulles | Remarques |
|---|---|---|---|
| Photolyse UV | Viridan au zénith, surface exposée | Nuit, profondeur, ombre | Dominant en surface diurne |
| Dénaturation thermique | > 40°C (très rapide), > 25°C (significatif) | < 5°C (négligeable) | Opère nuit et jour |
| Hydrolyse | Eau liquide disponible | Milieu sec, glace | Lente même en conditions optimales |

**Deux effets collectifs UV (distincts)** :
- **Halo UV** : l'indice de réfraction élevé de la VX dans l'UV dévie les photons incidents. Signature optique détectable.
- **Auto-protection sigmoïdale** : les molécules VX périphériques absorbent les UV et se dégradent, protégeant les molécules intérieures de la photolyse. La courbe de photolyse est sigmoïdale : lente au-dessus du seuil, brutalement accélérée en dessous.

Les deux mécanismes sont portés par le même réseau chromophorique V-Cu mais opèrent par des voies physiques distinctes (réfraction vs écrantage photochimique). La dénaturation thermique et l'hydrolyse sont des processus par molécule individuelle — leur taux ne dépend pas de la concentration.

**Durée variable du verrou** : le verrou est universel. Sa durée dépend des trois moteurs de dégradation (UV, chaleur, eau) et de la quantité de VX à dégrader. Pour une masse concentrée de VX (colonie, agrégat, tapis microbien) : auto-protection UV active → photolyse ralentie → verrou de l'ordre de jours. Pour une cellule isolée : quantité infime, pas de concentration suffisante pour l'auto-protection UV → les trois moteurs opèrent sans frein → verrou de l'ordre de minutes.

---

## La Vitogardine (VG)

**Nature** : protéine chaperon. Se lie à la VX en rapport 1:1 pour former le Viridium.

**Cofacteur** : cuivre (Cu). Pont V-Cu/Cu à l'interface VX-VG.

**Stabilité relative** : moins stable que la VX. Dénature en premier après la mort → libération de la VX libre. Fondement du verrou temporel.

---

## Le Viridium

**Définition** : complexe VX-VG verrouillé. Contenu dans toute cellule vivante d'un Vitoxira.

**Signaux optiques** :

| Signal | Longueur d'onde | Conditions d'émission | Portée | Stade prébiotique |
|---|---|---|---|---|
| Ambre passif | 500–650 nm | Toujours (VX intacte) | Longue | Actif |
| Halo UV | UV large spectre | VX intacte (vivant et récemment mort) | Courte à moyenne | Actif |
| Glow UV-violet | ~400–430 nm | Vivant uniquement (O₂ + métabolisme) | Longue | Latent (anoxique) |

**Glow — propriété latente** :
- Mécanisme : cycle peroxo bimétallique V(IV)–Cu(I) + O₂ au pont V-Cu/Cu
- Conditions requises : complexe VX-VG verrouillé + O₂ disponible + métabolisme actif
- **Latent en atmosphère anoxique** — la machinerie est structurellement en place au pont V-Cu/Cu, l'émission attend l'O₂

---

## Le verrou temporel

**Mécanisme** : après la mort, la VG dénature en premier (minutes). La VX intracellulaire se libère et monte en concentration. Le seuil létal pour les organismes voisins est atteint après un délai variable.

**Durée de référence** : ~3 jours en conditions marines tempérées (UV modérés, T ~15°C, eau liquide disponible).

**Cu²⁺ post-verrou** : le Cu²⁺ libéré dépend du type de mort. Mort naturelle : Cu²⁺ structurel de la VX seulement (modeste). Mort par VX étrangère : Cu²⁺ structurel + Cu²⁺ séquestré des structures cellulaires (intense). Ce pic de Cu²⁺ constitue un danger distinct, décalé dans le temps par rapport à la toxicité de la VX libre — voir §9 de `regles-de-base.md`.

---

## Les métaux de transition

### Vanadium

**Rôle** : cofacteur V-Cu de la VX.

**Phases minérales de la croûte de Vitoxis** :

| Famille minérale | Exemples | Mode de piégeage |
|---|---|---|
| Silicates magnésiens | Pyroxènes, amphiboles, olivines | Substitution isomorphe du Fe ou Cr — sites haute énergie de liaison |
| Oxydes mixtes | Magnétite vanadifère, ilménite | Incorporation en réseau cristallin dense |

**Extraction biologique** :
- Chélateurs : complexent V en solution, remontent vers la surface cellulaire
- Réducteurs : V³⁺ → V⁴⁺/V⁵⁺ (formes plus mobiles en solution)
- Nécessite fissures et pores accessibles dans la roche

### Cuivre

**Rôle** : cofacteur VG + pont V-Cu/Cu à l'interface VX-VG.

**Phases minérales de la croûte de Vitoxis** :

| Minéral | Formule | Contexte géologique |
|---|---|---|
| Chalcopyrite | CuFeS₂ | Filons hydrothermaux, roches volcaniques interstitielles |
| Bornite | Cu₅FeS₄ | Mêmes contextes, souvent associée à la chalcopyrite |
| Chalcocite | Cu₂S | Zones d'enrichissement supergène |

**Extraction biologique** :
- Acides organiques : abaissent le pH local → dissolution préférentielle des sulfures (Cu²⁺ mobile en milieu oxydant acide)
- Chélateurs : identiques aux chélateurs V, capturent Cu²⁺ libéré
- Réactivité plus directe que le vanadium en milieu légèrement acide

---

## L'acclimatation

**Définition** : exposition sub-létale à une VX étrangère → élargissement du spectre de reconnaissance de la VG de l'individu exposé.

**Propriétés** :
- Coûteuse métaboliquement
- Réversible (décline sans ré-exposition)
- Locale : spécifique au variant exposé, non transférable à d'autres variants

**Gradient de dangerosité du micro-halo** — voir §8c de `regles-de-base.md`.

---

## Le micro-halo

**Définition** : émission involontaire et continue de traces de VX par les cellules de surface d'un organisme vivant.

**En milieu marin** : diffusion passive dans l'eau, omnidirectionnelle. Bulle chimique lisible à distance variable selon la concentration.

**Micro-halo résiduel post-mortem** : pour une cellule isolée, le micro-halo cesse quasi instantanément à la mort. Pour un agrégat ou une colonie, les cellules périphériques peuvent continuer d'émettre quelques minutes avant que la dynamique de l'organisme mort ne prenne le dessus. Fenêtre d'ambiguïté chimique brève.

---

## Le fond VX océanique

**Définition** : concentration stationnaire de VX libre dans l'océan, maintenue par l'équilibre entre le flux continu de morts (libération de VX) et la dégradation (photolyse, thermolyse, hydrolyse).

**Propriétés** :
- Omniprésent dès que la biosphère atteint une densité suffisante
- Varie localement selon la densité du vivant, la profondeur, la température et l'exposition UV
- Distinct du micro-halo (signal individuel et actif) : le fond VX est un signal collectif et passif

**Conséquence** : tout organisme baigne en permanence dans un fond VX sub-létal auquel il est acclimaté. Ce fond est le bruit de fond chimique de la biosphère — voir §8b de `regles-de-base.md`.

