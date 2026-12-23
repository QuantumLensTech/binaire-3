# La famille O — le langage

**O, O+, O++.** Trois niveaux d'un même langage, selon le substrat :

| Niveau | Ce qu'il est |
| --- | --- |
| O | le binaire³ traduit sur processeurs binaires, octet par octet |
| O+ | l'hybride : le binaire avec un substrat natif en partie (les qubits et leur dictionnaire de Clifford) |
| O++ | le natif, sur un substrat dont la géométrie est celle du cube |

## Ce qui est décidé

- **O commence par une bibliothèque**, pas par une syntaxe : les mots, les chemins, les rangs, les dualités, la transmission, tirés des épreuves. Une syntaxe viendra quand la sémantique sera fixée.
- **O est indépendant de 3ODS** (JC, 19/12/2025).
- **Les types de O sont les unités du binaire³** : la lettre (2 bits), le mot (6 bits), le symbole (un chemin, 32 bits), la dualité (384 bits), l'opérateur (4 mots, 3 octets).
- **Les interfaces homme / machine restent binaires** : la frontière est la conversion exacte entre rang et bits.

## Le lien avec le code

La bibliothèque que construisent les 8 chantiers de ce dépôt est la base de O. O+ et O++ viendront des pilotes de substrats du chantier 1.
