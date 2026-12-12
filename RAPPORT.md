# Rapport · Projet TP dirigé LocaPro

**Étudiant :** login: ahyat - Ahyat GUESSOUM - INFO 4A -FISE

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 50 clients pour 10 unités : 10 locations confirmées, pas de surréservation. Table large : 18 colonnes d'attributs, 82,1 % de cases vides. EAV : 3 jointures pour 3 critères (4,12 ms, contre 2,65 ms en table large). | Le catalogue rentre mal dans des tables : la table large est presque vide (82 % de cases vides), et l'EAV demande une jointure par critère et met tout en texte. | MongoDB : un document par équipement, avec seulement ses attributs et leurs vrais types, lu sans jointure. |
| 2 | MongoDB | Location naïve : 46 locations confirmées pour 10 unités (cas de surréservation) ; location atomique : 10. Lecture d'une fiche : p95 de 1,0 ms avec 1 client, 4,2 ms avec 16 clients, pour 6590 lectures/s. | Le document règle le problème du modèle, et la mise à jour conditionnelle évite la surréservation. Mais sous charge, la latence monte (p95 multiplié par 4 à 16 clients) : chaque lecture repasse par le serveur alors que les fiches populaires ne changent pas. | Redis garde les fiches populaires et les paniers en mémoire : on a une lecture plus rapide, et les paniers expirent tout seuls. |
| 3 | Redis | À 16 clients : p95 de 1,94 ms depuis le cache contre 4,86 ms depuis MongoDB, et 15 228 lectures/s contre 6 042. Un tarif modifié reste périmé 10 s avec un cache de 10 s. Historique : 38 octets par événement, soit 413 Go pour un an, pour environ 8 Go de mémoire sur ma machine. | Redis est rapide car tout est en mémoire, mais tout doit tenir dans la mémoire d'une machine : un an d'historique (413 Go) ne rentre pas. Un cache peut aussi afficher une valeur périmée jusqu'à son expiration. | Cassandra écrit sur disque et répartit les données sur plusieurs machines : elle peut stocker un très gros volume d'événements, et continue de marcher si une machine tombe. Et résous donc le problème de volume de données |
| 4 | Cassandra | Écriture de 100 000 pages vues à 2 370 événements/s. Les 20 dernières pages d'un client en 3,22 ms. « Qui a regardé l'équipement 7 » est refusée, et prend 69,4 ms avec ALLOW FILTERING. Avec un nœud arrêté : ONE répond (2,42 ms), QUORUM répond (4,07 ms), ALL échoue. | Cassandra encaisse beaucoup d'écritures et continue de répondre quand un nœud tombe. Mais une table ne sert qu'une requête : sans la clé de partition, la requête est refusée ou lit toute la table, et il n'y a pas de jointure. On ne peut donc pas suivre des liens client → équipement → client pour faire des recommandations. | Neo4j enregistre directement les liens entre clients et équipements : on peut les suivre sur plusieurs sauts rapidement. |
| 5 | Neo4j | Recommandation à 2 sauts : 7,4 ms en Cypher contre 37,8 ms en SQL. À 3 sauts : 28,9 ms contre 1 247 ms. Pour « ponceuse pour la terrasse », le nom trouve 50 équipements dont 21 pour la terrasse, et 337 équipements pour la terrasse sont introuvables par le nom. | Le graphe est très rapide pour les recommandations, mais il ne trouve que ce qui est relié ou ce qui contient le bon mot. Quelqu'un qui cherche « ponceuse pour la terrasse » ne trouve pas les nettoyeurs haute pression, alors qu'ils servent aussi à ça. | Une base vectorielle compare le sens des mots et pas les mots eux-mêmes : elle permet trouver des équipements utiles même s'ils n'ont aucun mot en commun avec la recherche. |
| 6 | pgvector | ef_search = 320 (le plus grand testé), rappel@10 = 0,81 : l'objectif de 0,95 n'est pas atteint. MRR par mots/sens/ fusion : mots-clés 1,0 / 0,5 / 1,0 ; intention 0,62 / 0,77 / 0,88 ; référence 1,0 / 0,0 / 0,88. | La recherche par le sens trouve des équipements à partir d'une intention, même sans mot commun. Mais elle ne sait pas retrouver une référence exacte (MRR 0), et l'index HNSW est approché : il rate une partie des vrais voisins (rappel de 0,81 seulement). Aucune méthode n'est bonne partout. | On combine les deux recherches (fusion), et chaque donnée reste dans la base qui lui convient. Il reste à faire travailler toutes ces bases ensemble pendant une location : c'est l'assemblage. |
| 7 | Assemblage | Une location de 2 articles : 40,6 ms en version directe, 32,4 ms en version fiable. Panne du graphe pendant 7 locations sur 20 : en directe, 7 clients voient une erreur et 24 incohérences restent ; en fiable, aucune erreur, 7 événements en attente, 36 incohérences pendant la panne et 0 après le rattrapage (227 ms). | Il n'y a pas de transaction qui couvre les quatre bases. En version directe, si le graphe tombe, le client voit une erreur alors que sa réservation est passée, et les bases restent en désaccord. La boîte d'envoi règle ça, mais les bases ne sont d'accord qu'après le rattrapage. | Chaque donnée est maintenant dans la base qui lui convient, et l'assemblage résiste aux pannes : il reste à choisir l'architecture finale. |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

Toutes les mesures ont été faite sur mon ordinateur portable, avec un processeur Intel Core i5-1235U (12 processeurs logiques), sous Windows avec WSL2 (Ubuntu). WSL dispose de 7,6 Go de mémoire, partagés entre Docker et les autres programmes. Pendant les mesures, seuls VS Code et le navigateur étaient ouverts. Les temps dépendent beaucoup de la machine, et changent un peu d'une exécution à l'autre.

## Expériences

### Étape 1 · PostgreSQL

J'ai mesuré la recherche en EAV avec 4 critères (une jointure de plus par critère). On obtient comme médianes 4,70 ms, 3,03 ms, 4,25 ms et 2,00 ms.
Je m'attendais à ce que le temps augmente avec le nombre de jointures, mais ce n'est pas le cas. Chaque critère élimine des équipements donc il reste moins de lignes à joindre, et les écarts de quelques millisec sont surtout du bruit de mesure. Le défaut de l'EAV n'est donc pas la vitesse mais du au fait que la requête s'allonge d'une jointure par critère et que toutes les valeurs sont du texte (il faut écrire `valeur::int`), sans contrôle des types.


### Étape 2 · MongoDB

J'ai lu des fiches populaires avec 1, 2, 4, 8, 16 puis 32 clients simultanés, on obtient respectivement: 
p95 : 0,99 ms, 1,35 ms, 1,53 ms, 2,08 ms, 3,79 ms et 7,61 ms. Débit : 1906, 2675, 4002, 5496, 7110 et 7714 lectures/s.
La valeure de p95 double par rapport à 1 client à partir de 8 clients. Au-delà, le débit n'augmente presque plus, il reste assez stable : de 16 à 32 clients, il passe seulement de 7110 à 7714 lectures/s, alors que le p95 lui est quasiment double (3,79 → 7,61 ms). Le serveur MongoDB est saturé : les requêtes attendent leur tour, ce qui allonge surtout les plus lentes. Il refait pourtant le même travail pour des fiches qui n'ont pas changé, d'où l'intérêt d'un cache en mémoire.

### Étape 3 · Redis

Après avoir fait varier la durée du cache des fiches (2, 5, 10 puis 30 s), j'ai mesuré combien de temps l'ancien tarif restait affiché après une baisse de prix dans MongoDB : 2s, 5s, 10,1 s et 30s.
Le retard est égal à la durée du cache : la copie dans Redis n'est relue dans MongoDB qu'au moment où elle expire.
C'est un compromis, un cache long soulage MongoDB mais affiche un mauvais tarif plus longtemps alors qu'un un cache court est plus juste mais envoie plus de lectures à MongoDB. Dans ce cadre je choisirais un cache de 30s, car un retard de 30s sur un affichage est plus acceptable. Je supprimerais aussi la fiche du cache dès qu'une agence change un tarif, et le prix facturé serait toujours relu dans la base au moment de la réservation.

### Étape 4 · Cassandra
On créé une deuxième table, `consultations_par_equipement`, avec l'équipement comme clé de partition, et on l'a remplie avec les même 100 000 consultations.
Pour savoir qui a consulté l'équipement 7, elle répond en 3,15 ms, contre 117,04 ms avec "ALLOW FILTERING" sur la première table, soit environ 37 fois plus vite. 
Avec la nouvelle table, Cassandra ne lit qu'une partie, avec ALLOW FILTERING, elle doit parcourir toute la table sur tous les nœuds. Le temps d'ALLOW FILTERING varie aussi beaucoup d'une mesure à l'autre (69 ms lors de la première mesure, 117 ms ici), parce qu'il dépend de toute la table et de l'état des trois nœuds, alors que la table dédiée reste stable autour de 3 ms.
Conséquence : chaque consultation est écrite deux fois. La deuxième écriture a pris 27,27 s (3 667 événements/s), dnc le temps d'écriture total est à peu près doublé. 
En Cassandra, on fait comme d'habitude. On crée une table par requête et on accepte de dupliquer les données, puisque les écritures sont rapides..

### Étape 5 · Neo4j
J'ai comparé la recommandation en Cypher et en SQL pour l'équipement le plus loué (18180) et pour un équipement peu loué (n° 7).
Pour l'équipement très loué : 8,32 ms en Cypher et 37,66 ms en SQL. Pour l'équipement peu loué : 4,35 ms en Cypher et 40,28 ms en SQL.
Cypher est deux fois plus lent pour l'équipement très loué, parce qu'il a beaucoup plus de clients, donc beaucoup plus de liens à suivre. SQL met à peu près le même temps dans les deux cas : il doit parcourir et joindre une grande partie de la table, quel que soit l'équipement de départ. Le graphe profite donc beaucoup plus des équipements peu loués. Pour un équipement loué par énormément de clients, le parcours dans le graphe finirait par ralentir aussi.

### Étape 6 · pgvector

J'ai testé trois requêtes, une de chaque type, en regardant les 5 premiers résultats par mots, par le sens et par fusion.
- "tronçonneuse thermique" : les mots ne donnent que des tronçonneuses. Le sens se trompe complètement et ne donne que des scarificateurs. La fusion mélange les deux, mais garde une tronçonneuse en premier.
- "nettoyer la façade de ma maison" : les mots ne trouvent rien du tout, car aucun nom d'équipement ne contient ces mots. Le sens trouve des nettoyeurs haute pression, ce qui est exactement ce qu'il faut. La fusion donne le même résultat.
- "VK-982" : les mots trouvent directement la bonne visseuse. Le sens donne des équipements sans rapport, avec juste des références qui se ressemblent (VK-313, KV-538…). La fusion remet la bonne visseuse en premier.
Ces trois exemples vont dans le même sens que le tableau. Les mots marchent bien pour les références et les mots précis, le sens pour les intentions, et la fusion garde le meilleur des deux. C'est donc la fusion que je choisirais pour la barre de recherche.


### Étape 7 · Assemblage
J'ai fait durer la panne du graphe pendant 3, 7 puis 15 locations sur 20, avec la location fiable.
Il restait à chaque fois exactement autant d'evenement en attente que de locations faites pendant la panne : 3, 7 et 15. Le rattrapage avec propager() a pris 84 ms, 214 ms puis 345 ms.
C'est logique : chaque location faite pendant la panne laisse un événement dans la boîte d'envoi, et propager() doit ensuite les traiter un par un. Plus la panne dure, plus il y a de retard à rattraper, et pendant ce temps les recommandations ne tiennent pas compte de ces locations. Mais aucune location n'est perdue et aucun client ne voit d'erreur.

## Questions de l'étape 4

- **Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?**
 Il faut que R + W soit plus grand que 3. Les couples possibles sont donc (1, 3), (2, 2), (2, 3), (3, 1), (3, 2) et (3, 3). Dans ce cas, parmi les copies qu'on lit, il y en a forcément au moins une qui a reçu la dernière écriture. Le couple le plus utilisé est (2, 2), c'est-à-dire QUORUM pour lire et pour écrire.
- **Pourquoi QUORUM survit-il à la panne d'un nœud, et pas ALL ?**
 QUORUM a besoin de 2 copies sur 3. Quand un nœud est arrêté, il en reste 2, donc la lecture fonctionne encore (4,07 ms dans mon test). ALL a besoin des 3 copies : s'il en manque une, la lecture échoue. C'est ce que j'ai observé : ALL a renvoyé « Unavailable ».

## Questions de l'étape 7

- **Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?**
C'est Postgre qui vérifie s'il reste assez d'unités, donc c'est lui qui décide si la location a lieu ou non. Si on commençait par les autres bases, on pourrait par exemple ajouter la location dans le graphe, puis se rendre compte qu'il n'y a plus de stock. On aurait alors une location qui n'existe pas.
Pour l'évenement, l'idée est que la réservation et l'evenement soient enregistré en même temps. Si on l'écrivait juste après, et qu'une panne arrivait entre les deux, la réservation serait passée mais les autres bases ne seraient jamais au courant.

- **Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?**
En location directe, 7 clients sur 20 ont eu une erreur, alors que leur réservation était bien passée. Après la panne, il restait 24 incohérences, et rien ne venait les corriger.
En location fiable, aucun client n'a eu d'erreur. Pendant la panne, il y avait 36 incohérences, mais après propager() il n'en restait plus aucune.

- **Qu'est-ce qui rend chaque effet de propager() rejouable ? Que se passerait-il sans cela ?**
Certains effets ne posent pas de problème si on les refait : supprimer une fiche du cache, ou réécrire la même ligne dans Cassandra.
Pour le graphe, j'ai utilisé MERGE au lieu de CREATE, sinon on créerait la même relation deux fois. Pour le classement, c'est plus compliqué, car zincrby ajoute au score à chaque fois. J'ai donc gardé dans un ensemble Redis les réservations déjà comptées.
Sans ça, si un événement était rejoué après une panne, une location compterait deux fois dans le classement, et le graphe aurait des relations en double.

- **Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?**
Avec la boîte d'envoi, on ne perd aucune location : l'événement est enregistré en même temps que la réservation, et il finira par être appliqué aux autres bases. Toutes les bases finissent donc par être d'accord.
Mais pas tout de suite : pendant une panne, le graphe a du retard, et les recommandations ne tiennent pas compte des dernières locations.
On ne peut pas faire une seule transaction sur les quatre bases, parce qu'elles ne savent pas travailler ensemble de cette façon. Et même si c'était possible, il suffirait qu'une base tombe en panne pour bloquer toutes les locations.

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | un serveur principal et une copie de secours | transactions tout ou rien, et une quantité qui ne peut pas être négative | étape 1 : 10 locations pour 10 unités avec 50 clients |
| Catalogue des équipements | MongoDB | 3 copies (une principale et deux secondaires) | mise à jour atomique sur un document | étape 1 : 82,1 % de cases vides en table large ; étape 2 : 10 locations sur 10 en atomique, contre 46 en naïf |
| Panier | Redis | une copie principale et une copie de secours | le panier expire après 30 min ; perdre la dernière seconde en cas de panne est acceptable | étape 3 : p95 de 1,94 ms depuis le cache contre 4,86 ms depuis MongoDB |
| Cache des fiches et équipements les plus loués | Redis | une copie principale et une copie de secours | peut être en retard de la durée du cache ; se reconstruit à partir des autres bases | étape 3 : un tarif reste périmé pendant la durée du cache (2 à 30 s) |
| Historique de navigation | Cassandra | 3 copies sur 3 noeuds | lecture et écriture en Quorum | étape 4 : 2 370 écritures/s, et Quorum répond encore avec un noeud en panne ; étape 3 : un an d'historique ferait 413 Go, troplourd pour Redis |
| Recommandations | Neo4j | une copie principale et des copies en lecture | mis à jour avec un peu de retard, par la boîte d'envoi | étape 5 : 3 sauts en 28,9 ms contre 1 247 ms en SQL ; étape 7 : 0 incohérence après le rattrapage |
| Recherche (mots/sens) | PostgreSQL + pgvector | comme PostgreSQL | index approché (rappel de 0,81 avec ef_search = 320), avec fusion des recherches par mots et par sens | étape 6 : MRR de la fusion de 1,0 / 0,88 / 0,88 sur les trois types de requêtes |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**

Selon moi, c'est la boîte d'envoi qui poserait problème en premier. Dans mon expérience de l'étape 7, propager() a mis 345 ms pour traiter 15 événements, soit environ 23 ms par événement. Elle ne peut donc traiter qu'une quarantaine de locations par seconde. Avec cent fois plus d'utilisateurs, s'il y a plus de locations que ça, les événements s'accumulent plus vite qu'ils ne sont traités, et le retard du graphe et du classement ne fait qu'augmenter.
Je pense qu'il serait préférable de procéder par lots pour repousser cette limite là.