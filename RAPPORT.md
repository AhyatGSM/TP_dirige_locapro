# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <AhyatGSM> Ahyat GUESSOUM - INFO 4A -FISE

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 50 clients pour 10 unités : 10 locations confirmées, pas de surréservation. Table large : 18 colonnes d'attributs, 82,1 % de cases vides. EAV : 3 jointures pour 3 critères (4,12 ms, contre 2,65 ms en table large). | Le catalogue rentre mal dans des tables : la table large est presque vide (82 % de cases vides), et l'EAV demande une jointure par critère et met tout en texte. | MongoDB : un document par équipement, avec seulement ses attributs et leurs vrais types, lu sans jointure. |
| 2 | MongoDB | | | |
| 3 | Redis | | | |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Expériences

### Étape 1 · PostgreSQL

J'ai mesuré la recherche en EAV avec 4 critères (une jointure de plus par critère). On obtient comme médianes : 4,70 ms, 3,03 ms, 4,25 ms et 2,00 ms.
Le temps n'augmente pas : chaque critère élimine des équipements, donc il reste moins de lignes à joindre, et les écarts de quelques millisecondes sont du bruit de mesure. Le vrai défaut de l'EAV n'est donc pas la vitesse : la requête s'allonge d'une jointure par critère, et toutes les valeurs sont du texte (il faut écrire `valeur::int`), sans contrôle des types.


### Étape 2 · MongoDB

### Étape 3 · Redis

### Étape 4 · Cassandra

### Étape 5 · Neo4j

### Étape 6 · pgvector

### Étape 7 · Assemblage


## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
