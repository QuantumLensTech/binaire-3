# Binaire³ — Plan de construction du code, par 8

Jean-Christophe Ané · QuantumLens Research Initiative — 22/12/2026

Le code binaire³ se construit en 8 chantiers de 8 étapes, du bit au calcul, sur le matériel binaire actuel, qui travaille en octets. Chaque étape reprend ce qu’une épreuve a établi, et n’est acceptée que si son test le retrouve.

## Le principe

**La règle de JC** (22/12, 10 h 03) : « toujours tout diviser par 8 et toujours tout organiser par 8 équivalents pour faire le tout ». Les 8 chantiers ont la même forme : 8 étapes, chacune avec sa source et son test. 8 × 8 = 64, la taille d’une dualité ; c’est un rangement, pas une propriété du code.

**Les cardinalités** (JC, 22/12, 14 h 24) : « j’ai besoin des cardinalités pour organiser structurellement une pensée ou une fonction ». Chaque nombre du code désigne une seule chose :

| Cardinalité | Ce qu’elle désigne |
| --- | --- |
| 1 | le centre |
| 2 | la dualité : F1 et F2, M1 et M2 |
| 3 | les axes, les rôles A, B, C, les lettres d’un mot |
| 4 | le carré 2 × 2, les segments d’une dualité, les mots d’un opérateur |
| 6 | l’octaèdre, les faces du cube |
| 7 | Strassen, M1 à M7 |
| 8 | le cube, l’octet, les sens d’une image |
| 9 | le cycle de dualités |
| 12 | les arêtes, les cycles de l’horloge |

**L’octet au rang du qubit** (JC, 22/12) : sur le matériel binaire, le groupe primaire est l’octet, pas le bit. Il entre au même rang que le qubit et les autres groupes d’unités primaires : c’est le chantier 1.

**Ce qui existe déjà.** Une version 1 de la bibliothèque a été construite le 17/11 (`claude/Binaire3_v1_Rapport_de_construction.md`) : 15 modules en 8 couches, 49 tests, tout passe. Elle couvre l’essentiel des chantiers 2 à 5, d’après les épreuves 1 à 47 et 121. Les chantiers 1, 6, 7 et 8 viennent des épreuves 121 à 152 et de l’octet ; ils sont à construire. Son code n’a pas été gardé (JC, 22/12) : elle est à recréer, d’après son rapport de construction et le cahier des charges.

**Les règles de construction** (celles de la v1, gardées) :

- Une référence en Python, bibliothèque standard seule pour le cœur ; numpy pour les outils d’analyse seulement.
- Aucune table écrite à la main : tout se calcule à partir des règles. Rien n’est tiré au hasard dans le cœur.
- Les décisions se prennent sur des entiers : ℤ\[φ\] pour l’horloge, GF(P) pour les symboles, F3 pour l’algèbre.
- Chaque fonction porte dans sa docstring le statut de ce qu’elle fait (\[A\], \[V\], \[M\], \[délégué\], \[O\]) et sa source.
- Une étape \[O\] est un point d’accroche : une place prévue, vide, jamais inventée.
- Une performance nouvelle ne s’annonce qu’après une épreuve préenregistrée.

Dans les tableaux, la source renvoie aux épreuves du projet Binaire³ (`epreuveNN/`) ou à ses documents.

## Chantier 1 — L’octet : le binaire dessous

Le binaire³ s’écrit sur des octets ; ce chantier fixe comment, et ouvre la place des autres substrats au même rang. 4 mots font 3 octets, et le groupe du cube agit directement sur ces octets.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 1.1 | La lettre en octet : 4 lettres de 2 bits par octet, leur lecture dans chaque graine | `octet/octet_axe.py` \[V\] | les 162 octets de lettres légales des deux graines se relisent |
| 1.2 | Le mot et le pas en octets : 4 mots = 24 bits = 3 octets = 8 chiffres octaux ; 2 pas = 3 octets | `octet/octet_axe.py` \[V\] | aller-retour exact sur les 27 mots de chaque graine |
| 1.3 | Un octet par axe : 4 mots d’une graine rangés en 3 octets X, Y, Z | `octet/octet_axe.py` \[V\] | les octets refont les mots |
| 1.4 | Les opérations natives : κ = échange des bits de chaque lettre ; miroir d’un axe = complément puis échange ; rotation = permutation des 3 octets | `octet/octet_axe.py` \[V\] | les 48 isométries sur 3 octets égalent les 48 sur les positions ; le mur reste un mur |
| 1.5 | Le symbole : un rang de 32 bits en 4 octets, l’arithmétique dans GF(P), P = 2³² − 5 | épreuves 131, 138 \[V\] | inverse, multiplication et évaluation contre une référence en entiers |
| 1.6 | Les tailles alignées : matrice 24 octets, dualité 48, cycle 432, cube flashé 162, opérateur 3, Strassen 21 | `octet/octet_axe.txt`, épreuve 152 \[V\] | chaque taille recalculée depuis les règles |
| 1.7 | Le tassage d’un flux en octets, et le retour | v1, `tasser` \[délégué\] | 1 000 flux tassés puis relus au bit près |
| 1.8 | L’interface des substrats : un pilote par groupe primaire. L’octet est fait ; le qubit, l’ADN, les atomes, la lumière et les organoïdes ont leur place, vide, avec la fiche du critère du natif | `claude/Binaire3_Critere_Natif.md`, épreuve 79 \[A\] \[O\] | le pilote octet passe tous les tests ; les autres refusent proprement |

## Chantier 2 — La lettre et le mot

L’alphabet du code : 4 lettres sur le cercle de Gray, deux graines, 27 positions du cube 3 × 3 × 3. Presque tout est déjà dans la v1 et démontré dans la Théorie du binaire dual.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 2.1 | La lettre de Gray : γ, ν, μ ; F1 = {00, 01, 11}, F2 = {00, 10, 11} ; les murs ; la conjugaison | Théorie § 2 à 4 \[A\] \[V\] | distance de Hamming = quarts de tour sur les 16 couples |
| 2.2 | Les 27 positions, nz, les cellules, l’incidence | Théorie § 6 \[V\] | degrés 3, 4, 5, 6 du graphe d’un bit |
| 2.3 | Le mot : écrire, lire, l’indice ι, les murs π, l’ordre X et Y | Théorie T4.1, T4.2 \[V\] | 64 mots = 8 communs + 19 de F1 + 19 de F2 + 18 mêlés |
| 2.4 | Les stencils 14 et 13, les voisinages d’un bit et d’un cran | Théorie § 6 \[V\] | distances du stencil-14 : {2 : 51, 4 : 36, 6 : 4} |
| 2.5 | Les 48 isométries, les 24 rotations, les étiquettes canoniques des 12 arêtes | cahier v1 § 3 \[V\] \[délégué\] | identité à l’indice 3 ; table des étiquettes du cahier |
| 2.6 | Le diagnostic d’un mot illégal : mêlé, de l’autre graine, trois murs | Théorie corollaire 4.2 \[V\] | chacun des 64 mots classé comme dans la Théorie |
| 2.7 | Le mot comme unité d’octonion ; variable (sans absence) ou opérateur (avec absence) ; l’action T\_w | Théorie T7.1 à T7.5 \[A\] \[V\] | 46 mots légaux → 16 unités ; 1 344 triplets non associatifs sur 4 096 |
| 2.8 | La dualité du cube réel et de l’octaèdre imaginaire : F1, les 8 sommets sans absence ; F2, ses 6 centres de faces et son centre ; le pont φ | JC 22/12, `epreuve152/dual152.py` \[A\] \[V\] | 8 mots de F1 sans absence ; 6 + 1 mots de F2 ; φ envoie les meilleurs placements 8 − 1 sur des meilleurs 6 + 1 |

## Chantier 3 — Le pas et la mesure

Le flux avance par pas de 12 bits, deux mots entrelacés ; ses lois disent quels pas sont permis et rendent tout bit faux visible quand le temps est connu.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 3.1 | La loi du temps, définition du flux : la mesure à 4 temps, 1, 3 ou 5 bits par pas | Théorie § 8 \[A\] \[V\] | 182 pas : 54, 104 et 24 |
| 3.2 | La loi de référence, un cran par axe : aucun pas ne touche un mur | Théorie T8.9 \[A\] \[V\] | 86 pas (54 + 32) ; λ² = 50 |
| 3.3 | La loi d’un bit, régime continu | Théorie § 8 \[V\] | 54 pas ; λ² = 18 |
| 3.4 | Les garanties : parité des absences ; un bit faux vu quand le temps est connu ; un nombre impair de pas perdus vu | Théorie théorème 5.1 \[V\] | test exhaustif d’un bit faux sur un flux de 64 mesures |
| 3.5 | Le dialogue : 12 bits, F1x F2x F1y F2y F1z F2z ; séparer | cahier v1 § 4.3 \[A\] | (−1, −1, 0) dans les deux graines → 00 00 00 00 01 10 |
| 3.6 | L’amorçage (centre de F1) et le stop (centre de F2), à leur place d’horloge, j pair seulement | JC 13/12, épreuves 121 et 123 \[A\] \[M\] | 010001000110 ; stop à la mesure 16 : 111001100010 |
| 3.7 | L’état de repos : l’horloge continue, chaque segment porte 0, sans centre ni en-tête | JC 14/12, épreuve 147 \[A\] \[M\] | un en-tête de repos donne f = 0, qui n’est pas un format |
| 3.8 | Le mur comme retenue : pôle → mur → pôle opposé, sur un axe. Pas encore normatif : la place est prévue, l’option désactivée | JC 15/12, épreuve 125 \[A\] \[O\] | un bit faux reste vu à 100 % avec l’option ; capacité + 19 % |

## Chantier 4 — L’orientation

Chaque mesure arête → cellule → arête impose une rotation du cube ; le dialogue des deux graines lit l’orientation entière d’un objet, sans table. Tout est dans la v1.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 4.1 | Les 456 mesures sous un cran par axe ; la rotation par la cellule quand elle reste fixe | Théorie T8.10 \[V\] | 264 mesures par la cellule |
| 4.2 | La règle du pivot pour les 192 mesures mixtes | épreuve 44 \[V\] \[délégué\] | elle commute avec les 48 isométries ; angles 0° : 72, 90° : 96, 120° : 144, 180° : 144 |
| 4.3 | Les plus courts chemins de rotations depuis une arête | épreuves 44 et 46 \[V\] | 18 rotations en 1 mesure, 6 en 2 ; 1,25 en moyenne |
| 4.4 | La composition, et le suivi d’une arête par une graine | épreuve 46 \[V\] | une graine seule n’écrit que l’arête : deux orientations restent |
| 4.5 | Le profil mouvement : deux arêtes marquées, au même pas | épreuve 47 \[V\] \[délégué\] | 1,418 mesure par rotation, 34 bits |
| 4.6 | La lecture de l’orientation sans table, par f1 et f2 | épreuve 47 \[V\] | juste 3 000 fois sur 3 000 |
| 4.7 | Les relèvements dans ℍ (2O) et le nom des portes de Clifford | Théorie T10.5 à T10.7 \[V\] | S et H engendrent les 24 rotations ; T n’en est pas une |
| 4.8 | L’alerte d’orientation : la lecture composée et la lecture du dialogue doivent s’accorder | cahier v1 § 9 \[délégué\] | 2 000 rotations suivies sans alerte ; une rotation faussée alerte |

## Chantier 5 — Le temps et le lieu

L’horloge d’or situe chaque mesure parmi 1 728 phases ; la matrice et la dualité en font des unités qui se situent seules, dans le temps et dans l’espace. Les étapes 5.1 à 5.3 sont dans la v1, les suivantes viennent des épreuves 122 à 137.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 5.1 | ℤ\[φ\] exact ; l’angle d’or, F1 à +α, F2 à −α | Théorie § 9 \[A\] \[V\] | 144 α − 55 = φ^−12, exactement |
| 5.2 | 144 phases, 12 résidus, 1 728 adresses | Théorie T9.4, T9.5 \[V\] | arcs des 1 728 phases : {φ^−15 : 856, φ^−16 : 741, φ^−17 : 131} |
| 5.3 | La paire d’horloge une mesure sur 8, le non-retour, l’ordre d’or sur l’indice j | épreuve 45 \[délégué\] | les 18 paires du cahier ; décalage d’une mesure vu à la première lecture |
| 5.4 | La matrice (8 mesures) et la dualité (32 pas, 64 mots, 4 segments σ0 à σ3) ; le stop sur j pair | JC 14/12, épreuves 122 et 123 \[A\] \[M\] | une dualité seule se situe dans 96,7 % des cas sans bruit, jamais fausse |
| 5.5 | La retenue du cycle, forme croisée, ligne 4 de chaque matrice | épreuve 124 \[délégué\] | coût 7,17 bits par dualité ; cycle perdu dans 0,49 % des cas |
| 5.6 | Le lecteur qui pèse : alignement, phase, rotation et cycle en 64 pas | épreuves 124 et 130 \[délégué\] | adresse entière dans 94,8 % des cas à 10⁻², aucune fausse sur 18 000 |
| 5.7 | L’adresse d’espace : la retenue sur l’indice de Fibonacci (1, 3, 8, 21…), forme normale « le zéro d’abord », portée par le chemin et protégée par le code (4, 2) et son lecteur souple | épreuves 126, 129 à 132 \[délégué\] | adresse juste 99,6 % à 10⁻², au plus 0,12 % de fausses |
| 5.8 | L’horodatage doré : G·(T + n) mod P dans σ3 des matrices de données, déduit dans les en-têtes | JC 17/12, épreuve 137 \[A\] \[délégué\] | 100 % jusqu’à 3 × 10⁻² sur 7 matrices, sans lecture fausse |

## Chantier 6 — Le flux déroulé

La chaîne de transmission, du message au flux et retour, sans aucune lecture fausse depuis l’épreuve 140. Tout vient des épreuves 130 à 148 ; les scripts figés sont dans le projet.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 6.1 | Le segment et son rang : chaque segment porte un symbole de 32 bits, par le codage énumératif du chemin | épreuves 130, 131 \[délégué\] | aller-retour exact rang ↔ chemin |
| 6.2 | L’en-tête en parabole, d0 + d1·u + f·u² ; le format f sur 30 bits ; la tête et la queue emboîtées, profondeur 2, 3 ou 4 reconnue sans signal | épreuves 133, 134, 146, 147 \[délégué\] | f = 0 refusé ; profondeur reconnue à 0,3 point près |
| 6.3 | L’en-tête lu sur plusieurs cycles : f\_cy = f₀ − cy · 2¹⁴, une seule parabole | épreuve 148 \[délégué\] | sous tache à 10⁻² : 103 puis 192 en-têtes justes sur 200, aucun faux |
| 6.4 | Les données : RS(21, k) à points au hasard, décodeur souple (statistiques ordonnées, certificat de k + 2 accords) | épreuves 138 à 140 \[délégué\] | aucun bloc faux ; rendement 0,64 à 10⁻² |
| 6.5 | Le code produit RS(C + r, C) et son lecteur (lignes, colonnes, puis décodage conjoint) ; la table de parité | épreuves 141 à 145 \[délégué\] | la table de parité finale à 98 % de messages exacts |
| 6.6 | Le destinataire dans les symboles 1 et 2 ; le routage : émis, reçu, en transit | JC (héritage), épreuve 147 \[A\] \[délégué\] | aucun destinataire faux sur 480 messages |
| 6.7 | Le lecteur autonome : le centre, validé par le compte à rebours, sinon un cycle quelconque | épreuves 146, 147 \[délégué\] | 960 messages, tous les débuts justes |
| 6.8 | La chaîne de bout en bout : message → flux → message, dans un repère tourné inconnu | épreuves 140, 145 \[M\] | égal au témoin ; aucune lecture fausse affirmée |

## Chantier 7 — La matrice flashée

La voie flashée porte le flux en images : d’abord la spirale 8 × 8, puis le cube flashé, adopté le 21/12. Les épreuves 135 à 151 la fondent ; la vraie vue 3D reste à éprouver.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 7.1 | La spirale par graine : une dualité en image 8 × 8, du centre vers le bord ; les niveaux emboîtés | JC 16/12, épreuve 135 \[A\] \[délégué\] | le 4 × 4 est exactement σ0 ; l’anneau extérieur porte l’heure |
| 7.2 | Le cadrage : les 8 orientations du carré, la plus vraisemblable | épreuve 144 \[M\] | 17 100 images remises dans leur sens sur 17 100 |
| 7.3 | Les grandes listes sous les taches (256 chemins, 128 symboles) | épreuve 136 \[délégué\] | en-tête à 100 % avec une tache 3 × 3 par matrice, à 10⁻² |
| 7.4 | La face 6 × 6 : 32 cases en spirale (16 mots de F1, puis 16 de F2), le carré central 2 × 2 réservé | JC 21/12, épreuve 150 \[A\] \[délégué\] | 216 cases par cube ; faces opposées à 7 cases au moins dans le patron |
| 7.5 | Le cube : trois dualités, M1 et M2 sur deux faces opposées avec un demi-tour, les axes qui roulent d’un cycle à l’autre | JC 21/12, épreuves 150, 150 bis \[A\] \[M\] | parasite fixe : 40 sur 40 (8 × 8 : 9) |
| 7.6 | Le contrôle de face : 4 mots tirés de l’adresse, de la dualité et du côté, au centre de chaque face | épreuves 150, 151 \[délégué\] | intrus de même échelle : 40 sur 40, contre 7 à 27 sans contrôle |
| 7.7 | Le lecteur en deux passes : alignement monotone sur 6 cycles, en-tête jugé par les contrôles (G1 place 0, G2 le plus confirmé), puis un cube pris seulement si son contrôle est lu à sa place | épreuves 147 à 151 \[délégué\] | égal au témoin dans les 10 conditions ; 0 cube d’intrus pris |
| 7.8 | La vraie vue 3D (3 faces visibles, 24 rotations), l’échelle et le canal inconnus du lecteur, un contrôle qui dépende aussi du contenu | ouvert \[O\] | une épreuve à préenregistrer |

## Chantier 8 — Le calcul

Le binaire³ calcule par sa linéarité native sur F3 et par ses opérateurs, écrits en mots et en octets. Le calcul reste au binaire pour l’arithmétique ordinaire ; ce chantier porte ce que la structure apporte : les opérateurs, Strassen, les certificats.

| Étape | Ce qu’on construit | Source | Test d’acceptation |
| --- | --- | --- | --- |
| 8.1 | F3 et GF(27) = GF(3)\[x\] / (x³ − x − 1) ; les isométries comme matrices 3 × 3 sur F3 | Stratégie § 4, cahier v1 § 13 \[V\] | l’addition modulo 3 sur les valeurs d’une graine donne toujours une lettre légale ; le ou exclusif non (théorème 2.3) |
| 8.2 | Les octonions par Cayley-Dickson : la table, Q8, l’associateur | Théorie § 7 \[V\] | la constante 0xB2D8741EACC66A00 retrouvée, jamais écrite |
| 8.3 | Les certificats de calcul : la norme et la division | épreuves 17, 18 \[M\] | 99,6 % à 100 % de chaque sorte de faute vue, pour 87 % du coût |
| 8.4 | L’opérateur : 4 mots, un par position du carré 2 × 2, axes A, B, C ; 3 octets (α, β, γ) | épreuve 152 \[délégué\] | les octets refont les mots ; M1 = D7 D7 D7 |
| 8.5 | Strassen, M1 à M7, exécuté depuis ses 21 octets, et récursif par blocs | épreuve 152 \[V\] | exact sur F3 (6 561 couples) et sur les entiers ; 8 × 8 en 343 produits |
| 8.6 | Le cube de Strassen : M1 au centre, deux triangles sur deux faces opposées de l’octaèdre ; vue de F1 en 8 − 1, de F2 en 6 + 1 | JC 22/12, épreuve 152, `dual152.py` \[A\] \[V\] | 36 symétries ; 12 isométries du cube (D3d) ; 6 depuis le sommet actuel |
| 8.7 | Le contrôle d’un chemin d’opérateurs : le produit d’octonions le long du chemin voit l’ordre et le regroupement | épreuves 106, 107 \[M\] | 100 % des organes sautés, ajoutés ou remplacés ; 48 % des regroupements |
| 8.8 | Au-delà de Strassen : le produit 4 × 4 en 48 produits sur F3, la récursion 8 × 8 en 336 | littérature, Stratégie \[C\] \[O\] | une épreuve à préenregistrer |

## L’ordre de construction

On construit les chantiers dans l’ordre 1 à 8, et chaque chantier étape par étape. Une étape est faite quand son test passe ; un chantier est fait quand ses 8 tests passent.

1. **L’octet d’abord** : c’est le seul matériel disponible aujourd’hui, et tout le reste s’y range.
2. **Les chantiers 2 à 5** reprennent la v1 du 17/11, recoupée avec les épreuves 121 à 137, qui sont venues après elle.
3. **Le chantier 6** s’appuie sur les chantiers 1 (symboles) et 5 (dualité, horodatage).
4. **Le chantier 7** s’appuie sur le chantier 6 : le cube flashé porte les mêmes dualités.
5. **Le chantier 8** s’appuie sur les chantiers 1 et 2 seulement : il peut avancer en parallèle du 6 et du 7.

Les scripts figés des épreuves font foi pour les règles et les nombres, pas pour l’architecture : on les réécrit, on ne les copie pas.

## Ce qui reste hors du code

Selon la division de JC du 21/12 (binaire³ le code, 3ODS le système, GCU le cadre mathématique, famille O le langage), ce plan ne contient que le code. Le reste a sa place à l’étape 4, le plan GitHub :

- **3ODS, le système** : les couches L0 à L7, l’ARS, les droits ; le binaire³ y est L0 (l’horloge) et L1 (les pilotes de substrats).
- **GCU, le cadre mathématique** : la théorie et ses preuves, dont la plage n-bonacci des épreuves 115 à 120.
- **La famille O, le langage** : cette bibliothèque est la base de O, le binaire³ traduit sur processeurs binaires ; O+ (l’hybride, les qubits) et O++ (le natif) viendront des pilotes du chantier 1.
- **Les substrats réels** : qubits (épreuves 55 à 74, épreuve 86 préparée), ADN, atomes, organoïdes. Leurs pilotes restent vides jusqu’à l’expérimentation.

**Une contrainte pour l’étape 4** : le projet Binaire³ est plein à 98,5 % (1,97 Mo sur 2). Le code des épreuves devra vivre dans le dépôt GitHub, et le projet garder les synthèses.

## Les questions pour JC

- [ ] La v1 du 17/11 n’a pas d’archive (JC, 22/12) : les chantiers 2 à 5 la recréent. Réglé.
- [ ] La référence en Python d’abord, puis le chantier 1 en C pour le matériel : est-ce le bon ordre ?
- [ ] Le cube de Strassen : quelle diagonale et quel placement parmi les 24 cohérents ?
