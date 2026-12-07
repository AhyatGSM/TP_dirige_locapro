# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <AhyatGSM> Ahyat GUESSOUM - INFO 4A -FISE

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 50 clients pour 10 unités : 10 locations confirmées, pas de surréservation. Table large : 18 colonnes d'attributs, 82,1 % de cases vides. EAV : 3 jointures pour 3 critères (4,12 ms, contre 2,65 ms en table large). | Le catalogue rentre mal dans des tables : la table large est presque vide (82 % de cases vides), et l'EAV demande une jointure par critère et met tout en texte. | MongoDB : un document par équipement, avec seulement ses attributs et leurs vrais types, lu sans jointure. |
| 2 | MongoDB | Location naïve : 46 locations confirmées pour 10 unités (cas de surréservation) ; location atomique : 10. Lecture d'une fiche : p95 de 1,0 ms avec 1 client, 4,2 ms avec 16 clients, pour 6590 lectures/s. | Le document règle le problème du modèle, et la mise à jour conditionnelle évite la surréservation. Mais sous charge, la latence monte (p95 multiplié par 4 à 16 clients) : chaque lecture repasse par le serveur alors que les fiches populaires ne changent pas. | Redis garde les fiches populaires et les paniers en mémoire : on a une lecture plus rapide, et les paniers expirent tout seuls. |
| 3 | Redis | À 16 clients : p95 de 1,94 ms depuis le cache contre 4,86 ms depuis MongoDB, et 15 228 lectures/s contre 6 042. Un tarif modifié reste périmé 10 s avec un cache de 10 s. Historique : 38 octets par événement, soit 413 Go pour un an, pour 8 Go de mémoire sur ma machine. | Redis est rapide car tout est en mémoire, mais tout doit tenir dans la mémoire d'une machine : un an d'historique (413 Go) ne rentre pas. Un cache peut aussi afficher une valeur périmée jusqu'à son expiration. | Cassandra écrit sur disque et répartit les données sur plusieurs machines : elle peut stocker un très gros volume d'événements, et continue de marcher si une machine tombe. Et résous donc le problème de volume de données |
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

J'ai lu des fiches populaires avec 1, 2, 4, 8, 16 puis 32 clients simultanés, on obtient respectivement: 
p95 : 0,99 ms, 1,35 ms, 1,53 ms, 2,08 ms, 3,79 ms et 7,61 ms. Débit : 1906, 2675, 4002, 5496, 7110 et 7714 lectures/s.
La valeure de p95 double par rapport à 1 client à partir de 8 clients. Au-delà, le débit n'augmente presque plus, il reste assez stable : de 16 à 32 clients, il passe seulement de 7110 à 7714 lectures/s, alors que le p95 lui est quasiment double (3,79 → 7,61 ms). Le serveur MongoDB est saturé : les requêtes attendent leur tour, ce qui allonge surtout les plus lentes. Il refait pourtant le même travail pour des fiches qui n'ont pas changé, d'où l'intérêt d'un cache en mémoire.

### Étape 3 · Redis

Après avoir fait varier la durée du cache des fiches (2, 5, 10 puis 30 s), j'ai mesuré combien de temps l'ancien tarif restait affiché après une baisse de prix dans MongoDB : 2s, 5s, 10,1 s et 30s.
Le retard est égal à la durée du cache : la copie dans Redis n'est relue dans MongoDB qu'au moment où elle expire.
C'est un compromis : un cache long soulage MongoDB mais affiche un mauvais tarif plus longtemps alors qu'un un cache court est plus juste mais envoie plus de lectures à MongoDB. Dans ce cadre je choisirais un cache de 30s, car un retard de 30s sur un affichage est plus acceptable. Je supprimerais aussi la fiche du cache dès qu'une agence change un tarif, et le prix facturé serait toujours relu dans la base au moment de la réservation.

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
