# Binaire³

**Jean-Christophe Ané · QuantumLens Research Initiative**

Le binaire³ est un code qui donne au binaire une dimension géométrique. Une lettre de 2 bits est un point du cercle de Gray ; trois lettres font un mot, une position du cube 3 × 3 × 3 ; deux graines, F1 et F2, lisent les mêmes bits comme le cube réel et l'octaèdre imaginaire. Le binaire reste dessous et continue son travail : le binaire³ y ajoute le temps, l'orientation, l'intégrité et la structure.

> La contrainte donne le poids, la géométrie donne le sens.

Ce dépôt sert à **mettre le code en exécution** : le construire pas à pas, en octets, à partir de plus de 150 épreuves préenregistrées.

## Ce que contient le dépôt

| Dossier | Contenu |
| --- | --- |
| [`PLAN.md`](PLAN.md) | le plan de construction : 8 chantiers de 8 étapes, chacune avec sa source et son test |
| [`chantiers/`](chantiers/) | un dossier par chantier, du bit au calcul ; le code s'y construit |
| [`epreuves/`](epreuves/) | les épreuves préenregistrées, une archive par épreuve, et leur [index](epreuves/INDEX.md) |
| [`annexes/`](annexes/) | les projets voisins : GCU (le cadre mathématique), 3ODS (le système), la famille O (le langage) |
| [`docs/`](docs/) | les documents de référence |

## Les 8 chantiers

| Chantier | Ce qu'il construit | État |
| --- | --- | --- |
| [1. L'octet](chantiers/1-octet/) | le binaire dessous : 4 mots = 3 octets, un octet par axe, le groupe du cube sur les octets | première pierre posée |
| [2. La lettre et le mot](chantiers/2-lettre-et-mot/) | l'alphabet, les 27 positions, le cube réel et l'octaèdre imaginaire | à construire |
| [3. Le pas et la mesure](chantiers/3-pas-et-mesure/) | les lois du flux, le dialogue, l'amorçage et le stop | à construire |
| [4. L'orientation](chantiers/4-orientation/) | les rotations imposées par chaque mesure, la lecture de l'orientation | à construire |
| [5. Le temps et le lieu](chantiers/5-temps-et-lieu/) | l'horloge d'or, la dualité matricielle, l'adresse, l'horodatage | à construire |
| [6. Le flux déroulé](chantiers/6-flux-deroule/) | la chaîne de transmission, du message au flux et retour | à construire |
| [7. La matrice flashée](chantiers/7-matrice-flashee/) | la spirale, puis le cube flashé et son contrôle de face | à construire |
| [8. Le calcul](chantiers/8-calcul/) | les opérateurs en octets, Strassen sur le cube, les certificats | à construire |

## La méthode

- **Chaque résultat vient d'une épreuve préenregistrée** : règles, prédictions et md5 figés avant le lancement ; les lectures faites après coup sont marquées comme telles. Un verdict figé n'est jamais réécrit.
- **Les statuts** : [A] une décision de JC ; [V] vérifié ou démontré ; [M] mesuré ; [délégué] un choix technique de Claude, sur mandat ; [C] une lecture ; [O] ouvert.
- **La division des projets** (JC, 21/12/2026) : le binaire³ est le code ; 3ODS, le système ; GCU, le cadre mathématique ; la famille O, le langage.

## Où en est le dépôt

**Livraison 1** (22/12/2026) : le plan, les 8 chantiers, les épreuves 115 à 152, les annexes.

**À venir** : les épreuves 10 à 114 et les documents de référence (livraison 2), puis le code des chantiers.
