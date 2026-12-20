# TP3 : Réplication et tolérance aux pannes

## Introduction

Les applications manipulent aujourd'hui des volumes massifs de données et doivent garantir une haute disponibilité. La réplication est donc un élément central de l'architecture. C'est un mécanisme fondamental des systèmes de gestion de bases de données modernes, en particulier des bases NoSQL. Elle assure la continuité du service en cas de panne, et elle améliore les performances en répartissant la charge de travail entre les nœuds.

## 1. Principe général de la réplication

### 1.1 Définition

La réplication est le processus qui consiste à copier et maintenir des données sur plusieurs nœuds (serveurs) au sein d'un même cluster. Il existe deux grandes familles de modèles :

| Caractéristique | Primaire / secondaires | Multi-maîtres |
|---|---|---|
| Nœuds acceptant les écritures | Un seul nœud, le primaire | Plusieurs nœuds |
| Rôle des autres nœuds | Les secondaires recopient les opérations du primaire et peuvent servir les lectures | Chaque nœud propage ses modifications aux autres |
| En cas de panne | Les secondaires élisent un nouveau primaire | Plus résilient : les nœuds disponibles continuent d'accepter les écritures |
| Avantage | Une seule source d'écriture | Améliore la disponibilité en écriture |
| Limites | Dépendance au primaire pour toutes les écritures | Conflit si deux nœuds modifient le même document en même temps |
| Exemple | MongoDB | CouchDB |

### 1.2 Objectifs

La réplication répond à plusieurs besoins :

- **Tolérance aux pannes** : si un nœud tombe, une autre réplique contient les données et le service continue de fonctionner.
- **Haute disponibilité** : les données restent accessibles pendant une maintenance ou une panne, sans interruption visible pour l'utilisateur.
- **Passage à l'échelle en lecture** : les requêtes de lecture peuvent être réparties entre plusieurs répliques, ce qui décharge le nœud qui accepte les écritures.
- **Réduction de la latence** : placer une réplique à proximité des utilisateurs diminue le temps de réponse.

### 1.3 Architectures des systèmes distribués

Un système de base de données distribué repose sur un ensemble de nœuds interconnectés, qui coopèrent pour stocker et servir les données. Les nœuds d'une grappe de serveurs échangent constamment des messages : ils répliquent les données, transmettent des confirmations et vérifient l'état de chacun. Cette interconnexion permet au système de rester cohérent et réactif, même dans un environnement distribué.

## 2. Architecture maître-esclave

![Architecture maître-esclave](Captures/schema_maitre_esclave.png)

### 2.1 Principe de fonctionnement

L'architecture maître-esclave est un modèle de réplication asymétrique, dans lequel les rôles sont clairement séparés entre les nœuds du cluster.

### 2.2 Rôles et responsabilités

#### 2.2.1 Le nœud maître

Le nœud maître, appelé *primary* dans MongoDB, est le seul responsable des écritures. Il centralise toutes les opérations d'insertion, de mise à jour et de suppression.

1. Il reçoit une requête d'écriture du client.
2. Il enregistre l'opération dans un journal interne, l'oplog.
3. Il applique la modification à ses données locales.
4. Il envoie un accusé de réception au client.
5. Il lance ensuite la propagation vers les esclaves, de façon asynchrone.

#### 2.2.2 Les nœuds esclaves

Les nœuds esclaves, appelés *secondaries* dans MongoDB, ont pour rôle principal de maintenir une copie à jour des données du maître.

1. Chaque esclave se connecte au maître.
2. Il lit en continu l'oplog du maître.
3. Il applique les opérations pour garder sa copie synchronisée.
4. Il peut servir les requêtes de lecture, si cela est configuré.

### 2.3 Détection des pannes

#### 2.3.1 Défaillance d'un esclave

Si un esclave tombe en panne, le maître s'en aperçoit rapidement grâce aux échanges réguliers entre les nœuds. L'absence de réponse ou un délai anormal est vite détecté. Le maître peut alors :

- marquer le nœud comme inactif ;
- réessayer la connexion plus tard ;
- réaffecter la charge à un autre nœud actif.

#### 2.3.2 Défaillance du maître

La défaillance du maître est beaucoup plus critique, car c'est lui qui centralise les écritures et la coordination. Pour assurer la continuité du service, une élection automatique est déclenchée :

1. Les esclaves détectent l'absence du maître.
2. Un algorithme de consensus distribué est lancé. MongoDB utilise une variante de Raft.
3. Les nœuds restants négocient entre eux pour désigner un nouveau maître.
4. Le nœud disposant de la priorité la plus élevée et des données les plus récentes est élu.
5. Le nouveau maître commence à accepter les écritures.

### 2.4 Problème du split-brain

Supposons une panne réseau qui découpe le cluster en deux groupes incapables de communiquer. Chaque groupe peut croire que l'autre est tombé en panne, et tenter d'élire un nouveau maître. On se retrouve alors avec deux maîtres simultanés, et la cohérence du système n'est plus garantie. C'est le problème du *split-brain*.

**Solution** : on n'autorise que le groupe qui contient la majorité des nœuds à continuer de fonctionner, à élire un maître et à traiter les requêtes. L'autre groupe reste inactif jusqu'au rétablissement du réseau.

En cas d'absence de majorité absolue, aucune élection n'est possible, et tout le système passe en mode dégradé. Pour éviter ce cas, certains SGBD utilisent un nœud fictif appelé **arbitre**. L'arbitre ne stocke aucune donnée : il participe seulement au vote, ce qui permet d'obtenir une majorité absolue. C'est précisément cette stratégie qui est adoptée par MongoDB.

## 3. Réplication synchrone et asynchrone

### 3.1 Réplication synchrone

L'écriture n'est confirmée au client qu'après sa copie sur une ou plusieurs répliques.

### 3.2 Réplication asynchrone

L'écriture est confirmée dès qu'elle est acceptée par le nœud maître. La copie sur les répliques se fait ensuite en arrière-plan.

### 3.3 Comparaison

| Critère | Asynchrone | Synchrone |
|---|---|---|
| Moment de la confirmation | Après l'écriture sur le nœud principal | Après la copie sur les répliques |
| Latence | Faible | Plus élevée |
| Risque de perte en cas de panne | Oui, pour les écritures non propagées | Faible |
| Disponibilité des écritures | Élevée | Dépend des répliques |

Sur MongoDB, la réplication est asynchrone par défaut. Le *write concern* permet d'exiger une confirmation plus forte (voir la section 5.2).

## 4. Implémentation avec MongoDB

### 4.1 Le replica set

Un replica set est le mécanisme utilisé par MongoDB pour implémenter la réplication. C'est un ensemble de processus `mongod` qui maintiennent chacun une copie identique des mêmes données. Il forme une seule unité logique : l'application s'y connecte comme à un serveur unique, et le groupe gère lui-même la réplication et les basculements.

On y trouve trois types de membres :

- **Primary** (maître) : accepte les écritures ;
- **Secondary** (esclave) : recopie les opérations du primaire ;
- **Arbiter** (arbitre) : participe au vote, sans stocker de données.

### 4.2 Configurer un replica set

Pour simuler un replica set, chaque instance du groupe doit être configurée avec les mêmes paramètres de base :

- un nom commun ;
- un port d'écoute unique ;
- un répertoire de données dédié.

#### 4.2.1 Exemple de configuration avec Docker

- Nom : `monReplica7`
- Ports d'écoute : `27018`, `27019`, `27020` sur la machine hôte (le port `27017` dans chaque conteneur)
- Répertoires de données : volumes `disque1`, `disque2`, `disque3`

**Étape 0 : créer un réseau commun aux trois serveurs**

```bash
docker network create monReplica
```

**Étape 1 : créer les trois volumes de données**

```bash
docker volume create disque1
docker volume create disque2
docker volume create disque3
```

**Étape 2 : démarrer les serveurs**

```bash
docker run --name serveur1 --network monReplica -p 27018:27017 -v disque1:/data/db mongo:7 --replSet monReplica7
docker run --name serveur2 --network monReplica -p 27019:27017 -v disque2:/data/db mongo:7 --replSet monReplica7
docker run --name serveur3 --network monReplica -p 27020:27017 -v disque3:/data/db mongo:7 --replSet monReplica7
```

**Étape 3 : initialiser le replica set**

On se connecte au premier serveur, puis on initialise le groupe et on ajoute les autres membres :

```bash
docker exec -it serveur1 mongosh
```

```javascript
rs.initiate()
rs.add("serveur2:27017")
rs.add("serveur3:27017")
```

> **Remarque** : sans paramètre, `rs.initiate()` enregistre le premier membre sous le nom d'hôte par défaut, c'est-à-dire l'identifiant du conteneur. Cet identifiant change si le conteneur est recréé. Pour une configuration stable, il vaut mieux passer la configuration complète avec `serveur1:27017`.

#### 4.2.2 Options de chaque membre

Des options permettent d'ajuster le comportement de chaque membre :

- `priority` : probabilité de devenir primaire ;
- `hidden` : membre invisible pour les applications, utile pour les sauvegardes ou l'analyse ;
- `slaveDelay` / `secondaryDelaySecs` : secondaire volontairement en retard, pour se protéger d'une erreur humaine.

#### 4.2.3 Observation après une pause

J'ai laissé les serveurs tourner dans leurs conteneurs, puis je me suis arrêté à cette étape. En reprenant, j'ai remarqué que `serveur1` était devenu secondaire et que `serveur3` était devenu primaire. `rs.status()` confirme qu'une élection a eu lieu entre-temps, à la suite d'une panne. C'est cette nouvelle configuration que je vais utiliser pour la suite du TP.

### 4.3 Gestion des données

#### 4.3.1 Écriture

On commence par créer une base et une collection :

```javascript
// création
use demo1
db.createCollection("personnes")

// insertion
db.personnes.insertOne({ nom: "Hugo" })
db.personnes.insertOne({ nom: "Samy" })
db.personnes.insertOne({ nom: "Youcef" })

// lecture
db.personnes.findOne()
```

Résultat :

```javascript
{ _id: ObjectId('6b27f931a180454398660c36'), nom: 'Youcef' }
```

La connexion se fait sur le serveur 3, qui est le primaire à ce moment-là, et les écritures sont autorisées.

#### 4.3.2 Lecture sur un membre secondaire

##### Principe

Par défaut, un membre secondaire refuse les requêtes de lecture. Le serveur renvoie alors l'erreur `not primary and secondaryOk=false`. Cette protection existe parce qu'un secondaire peut être en retard par rapport au primaire : ses données ne sont pas forcément à jour.

Pour lire sur un secondaire, le client doit signaler qu'il accepte cette situation. La requête porte alors un drapeau nommé **secondaryOk**.

##### Selon l'outil utilisé

- **Ancien shell `mongo`** : la connexion n'envoie pas ce drapeau par défaut. Il faut donc appeler `rs.slaveOk()` ou `rs.secondaryOk()` avant de lire sur un secondaire. Sans cet appel, la lecture est refusée. C'est le cas dans le tutoriel du cours.
- **`mongosh`** (version 7.0.48, utilisée dans ce TP) : lorsque la connexion est directe à un membre, affichée `[direct: ...]`, le pilote envoie le drapeau automatiquement. La lecture réussit sans commande supplémentaire.

##### Vérification réalisée

```bash
# connexion à un secondaire
docker exec -it serveur2 mongosh
```

```javascript
show collections
db.personnes.find()
```

![Lecture sur le secondaire](Captures/1.png)

Après l'insertion de trois documents sur le primaire (`Youcef`, `Samy`, `Hugo`), une lecture depuis un secondaire renvoie les trois documents. Cela montre que la réplication fonctionne, et que la lecture sur un secondaire est permise par la connexion directe.

##### Ce qu'il faut retenir

L'accès en lecture à un secondaire dépend de la connexion et de l'outil utilisé, et pas seulement du rôle du serveur. Le serveur protège les données en refusant la lecture par défaut. Le client doit ensuite l'autoriser explicitement.

#### 4.3.3 Écriture depuis un secondaire

Une écriture tentée sur un secondaire est refusée.

![Écriture refusée sur un secondaire](Captures/2.png)

### 4.4 Simulation d'une panne

On arrête le primaire avec `Ctrl+C` (dans mon cas, `serveur3`). Les terminaux de `serveur1` et `serveur2` s'agitent : il faut attendre quelques instants, le temps que l'élection se termine.

On se connecte ensuite à `serveur2` : il est devenu primaire.

![serveur2 devenu primaire](Captures/3.png)

Pendant ce temps, `serveur3` est hors service.

![serveur3 hors service](Captures/4.png)

### 4.5 Ajout d'un nœud arbitre

On crée d'abord un volume dédié, puis on lance l'arbitre dans son conteneur :

```bash
docker volume create arbitre1
docker run --name arbitre1 --network monReplica -p 27021:27017 -v arbitre1:/data/db mongo:7 --replSet monReplica7
```

Depuis le primaire, on tente l'ajout de l'arbitre :

```javascript
rs.addArb("arbitre1:27017")
```

L'ajout échoue avec l'erreur suivante :

```
MongoServerError[NewReplicaSetConfigurationIncompatible]: Reconfig attempted to install a config that would change the implicit default write concern. Use the setDefaultRWConcern command to set a cluster-wide write concern and try the reconfig again.
```

L'erreur signale que l'ajout de l'arbitre modifierait la valeur implicite du *write concern* par défaut. Il faut donc fixer cette valeur explicitement, à l'échelle du cluster, puis retenter l'ajout :

```javascript
db.adminCommand({ setDefaultRWConcern: 1, defaultWriteConcern: { w: 1 } })
rs.addArb("arbitre1:27017")
```

Après la retente, l'ajout réussit.

![Arbitre ajouté](Captures/5.png)

## 5. Commandes de surveillance et cohérence

### 5.1 Commandes de surveillance

#### 5.1.1 `rs.conf()`

Affiche la configuration statique du replica set :

- la liste des membres avec leur identifiant ;
- les adresses (`hôte:port`) ;
- la priorité de chaque nœud ;
- le droit de vote de chaque membre.

`rs.config()` est un alias de cette commande.

#### 5.1.2 `rs.status()`

Affiche l'état dynamique du groupe, en temps réel :

- le nœud actuellement primaire ;
- l'état de synchronisation des secondaires ;
- le décalage de réplication (*replication lag*) ;
- la santé de chaque nœud (`health` : 1 = en ligne, 0 = hors ligne).

#### 5.1.3 `db.hello()`

Indique si le nœud connecté est le primaire (`isWritablePrimary`) et fournit des informations sur le replica set. Cette commande remplace `rs.isMaster()`, qui est déprécié.

### 5.2 Gestion de la cohérence

MongoDB privilégie par défaut une cohérence forte : les lectures et les écritures passent par le primaire. Deux paramètres permettent d'ajuster ce comportement.

#### 5.2.1 Read preference (préférence de lecture)

- `primary` : lecture uniquement depuis le primaire (valeur par défaut) ;
- `primaryPreferred` : primaire si disponible, sinon secondaire ;
- `secondary` : lecture uniquement depuis les secondaires ;
- `secondaryPreferred` : secondaire si disponible, sinon primaire ;
- `nearest` : lecture depuis le nœud le plus proche, avec une latence minimale.

#### 5.2.2 Write concern (niveau de garantie d'écriture)

- `w: 1` : confirmation après écriture sur le primaire uniquement ;
- `w: "majority"` : confirmation après réplication sur la majorité des nœuds ;
- `w: N` : confirmation après réplication sur N nœuds.

> **Remarque** : la valeur par défaut n'est pas toujours `w: 1`. Depuis MongoDB 5.0, la valeur implicite est en général `majority`. Elle peut être vérifiée avec la commande `db.adminCommand({ getDefaultRWConcern: 1 })`.