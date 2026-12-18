# TP3 : Réplication et tolérance aux pannes

## Introduction
Dans un contexte ou les applications doivent gérer des volumes massifs de données toute une garantissant une haute disponibilité, le principe de réplication devient un élement central de l'architecture. Ce principe est devenu un mécanisme fondamental dans les systemes de gestion de BDD modernes particuliérement les NoSQL car elle permet non seulement d'assurer la continuité du service en cas de panne mais aussi d'ameliorer les performances en ditsribuant la charges de travail sur les differents noeuds.

## Principe général de l aréplication

### Définition
La réplication est le processus qui consiste à copier et maintenir des données sur plusieurs noeuds (serveurs) au sein d'un meme cluster. Il existe deux grandes familles de modèles: 
| Caractéristique | Primaire / secondaires | Multi-maîtres |
|---|---|---|
| Nœuds acceptant les écritures | Un seul nœud, le primaire | Plusieurs nœuds |
| Rôle des autres nœuds | Les secondaires recopient les opérations du primaire et peuvent servir les lectures | Chaque nœud propage ses modifications aux autres |
| En cas de panne | Les secondaires élisent un nouveau primaire | Plus résilient. les noeuds disponibles continuent.a accepter les ecritures|
| Avantage | Une seule source d'écriture | Améliore la disponibilité en écriture |
| Limites | Dépendance au primaire pour toutes les écritures | Conflit si deux nœuds modifient le même document en même temps |
| Exemple | MongoDB | CouchDB |

### Objectifs
La réplication répond à plusieurs besoins :

- Tolérance aux pannes : si un nœud tombe, une autre réplique contient les données et le service continue de fonctionner.
- Haute disponibilité : les données restent accessibles pendant une maintenance ou une panne, sans interruption visible pour l'utilisateur.
- Passage à l'échelle en lecture : les requêtes de lecture peuvent être réparties entre plusieurs répliques, ce qui décharge le nœud qui accepte les écritures.
- Réduction de la latence : placer une réplique à proximité des utilisateurs diminue le temps de réponse.

### Architectures des systèmes distribués
Un systeme de BDD distirbué repose sur un ensemble de noeads interconnectés qui cooperent pour stocjer et servir les données. Tous les d'une grappe de serveurs sont connéctés et échangent constamment des messages pour repliquer les données, treansmeyyre des confirlations, verifier l'etat de chacun des noeuds. Cette interconnexion permet au système de rester cohérent et réactif meme dans un environnement distribué

## Architecture Maitres-esclabe

### Principe de fonctionnement
L’architecture maˆıtre-esclave est un modele de r´eplication asym´etrique o`u les rˆoles
sont clairement s´epar´es entre les diff´erents nœuds du cluster.
(photo diagramme)

### Roles et resonsabilités

#### Le noeud maotre
Le noeud maitre également appelé primay dans MongoDB, est l'unique responsable des écritures. IL centralise toutes les opérations d'insertion, de mise à jour et de suppression.
- Le maitre reçoit une requete d'écriture du client (insertion, mise a jour, suppression)
- il enregistre l'opération dans un journal interne (oplog)
- Il applique la modification à ses données locales
- Il envoie un accusé de reception au client
- il initie ensuit ela propagation vers esclaves (replication asynchrone)

#### Les noeuds esclaves
Les nœuds esclaves, ou secondaries, ont pour role principal de maintenir une copie a jour des donn´ees du maˆıtre.
1. Chaque esclave se connecte au maˆıtre
2. Il lit en continu le journal d’op´erations (oplog) du maˆıtre
3. Il applique les op´erations pour maintenir sa copre synchronis´ee
4. Il peut servir les requˆetes de lecture si configur´e pour cela

### Détection des pannes

#### Défaillence de 'lescalve
Si un esclave tombe en panne, le maˆıtre s’en aper¸coit rapidement grˆace aux ´echanges
r´eguliers entre nœuds. L’absence de r´eponse ou un d´elai anormal est vite d´etect´e. Le
maˆıtre peut alors :
— Marquer le nœud comme inactif
— R´eessayer la connexion plus tard
— R´eaffecter la charge `a un autre nœud actif

#### Défaillence du maitre 
La d´efaillance du maˆıtre est beaucoup plus critique car c’est lui qui centralise les
´ecritures et la coordination. Pour assurer la continuit´e du service, un processus d’´election
automatique est d´eclench´e.
Processus d’´election :
1. Les esclaves d´etectent l’absence du maˆıtre
2. Un algorithme de consensus distribu´e est lanc´e (Paxos, Raft)
3. Les nœuds restants n´egocient entre eux pour d´esigner un nouveau maˆıtre
4. L’esclave avec la priorit´e la plus ´elev´ee et les donn´ees les plus r´ecentes est ´elu
5. Le nouveau maˆıtre commence `a accepter les ´ecritures