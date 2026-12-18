# TP n°1, Exemples de systèmes NoSQL : clé-valeur (REDIS) et documentaires (MongoDB)

## 1. Introduction

Les bases NoSQL (« Not only SQL ») regroupent des systèmes qui s'écartent du modèle relationnel. On en distingue quatre familles, présentées dans le tableau 1. Ce TP en étudie deux : Redis, de type clé-valeur, et MongoDB, de type documentaire.

**Tableau 1 : Les quatre familles de bases NoSQL**

| Famille | Principe | Exemples |
|---|---|---|
| Clé-valeur | Chaque donnée est un couple clé/valeur | Redis, DynamoDB |
| Documentaire | Documents structurés (JSON/BSON), schéma souple | MongoDB, CouchDB |
| Colonnes larges | Données stockées par colonnes, distribuées à grande échelle | Cassandra, HBase |
| Graphes | Nœuds et relations entre eux | Neo4j |

## 2. Partie 1 : Redis

Redis est une base clé-valeur : chaque donnée est un couple (clé, valeur), et la clé sert à retrouver la valeur. Ses données sont principalement stockées en mémoire vive (RAM), ce qui explique sa rapidité.

### 2.1 Installation et démarrage

Deux solutions existent : installer Redis sur la machine, ou utiliser Docker. J'ai choisi Docker. Le conteneur se lance avec l'option `-d`, pour le faire tourner en arrière-plan, puis on ouvre l'interface en ligne de commande :

```bash
docker run -d --name my-redis redis
docker exec -it my-redis redis-cli
```

### 2.2 Opérations de base (CRUD)

**Tableau 2 : Opérations CRUD dans Redis**

| Opération | Commande | Exemple | Résultat |
|---|---|---|---|
| Create | `SET clé valeur` | `SET nom "Mehamli"` | OK |
| Read | `GET clé` | `GET nom` | "Mehamli" |
| Update | `SET clé valeur` (écrase) | `SET nom "Dupont"` | OK |
| Delete | `DEL clé` | `DEL nom` | 1 si supprimée, 0 sinon |

`DEL` renvoie le nombre de clés effectivement supprimées.

`INCR clé` et `DECR clé` incrémentent et décrémentent une valeur entière. Si la clé n'existe pas, elle est créée à 0 avant l'opération. Si la valeur n'est pas un entier, Redis renvoie une erreur.

### 2.3 Durée de vie des clés (TTL)

Une clé peut expirer automatiquement :

- `SET clé valeur EX 60` définit une durée de vie de 60 secondes à la création (`PX` pour des millisecondes) ;
- `EXPIRE clé 60` ajoute une durée de vie à une clé existante ;
- `TTL clé` renvoie le temps restant en secondes : `-1` si la clé n'a pas de durée de vie, `-2` si elle n'existe pas ;
- `PERSIST clé` supprime la durée de vie.

### 2.4 Structures de données

#### 2.4.1 Listes

`LPUSH` et `RPUSH` insèrent un élément à gauche ou à droite. `LRANGE clé 0 -1` affiche toute la liste : les index commencent à 0, et `-1` désigne le dernier élément. `LPOP` et `RPOP` retirent un élément.

#### 2.4.2 Ensembles

Un ensemble ne contient pas de doublons et n'est pas ordonné. `SADD clé val1 val2 ...` ajoute des éléments, `SMEMBERS clé` les affiche. Comme l'ordre n'est pas garanti, la suppression se fait par valeur avec `SREM clé val1`. `SUNION` renvoie l'union de deux ensembles, où chaque élément n'apparaît qu'une fois.

#### 2.4.3 Ensembles ordonnés (sorted sets)

Chaque élément est associé à un score numérique, et les éléments sont triés par score croissant.

- `ZADD clé score1 val1 score2 val2` ajoute les éléments ;
- `ZRANGE clé 0 -1 WITHSCORES` affiche les éléments avec leur score ; l'option `REV` inverse l'ordre (`ZREVRANGE` dans les anciennes versions) ;
- `ZRANK clé val` donne la position d'un élément ;
- `ZREM` supprime un élément ;
- `ZUNIONSTORE` calcule l'union de plusieurs ensembles ordonnés et la stocke dans une nouvelle clé.

#### 2.4.4 Hashs

Un hash associe des champs à une clé, comme un petit objet. `HSET clé champ valeur [champ valeur ...]` crée ou modifie plusieurs champs en une commande (`HMSET` est obsolète depuis Redis 4). `HGET clé champ` lit un champ, `HGETALL` lit tous les champs, `HVALS` renvoie les valeurs seules et `HINCRBY clé champ incrément` incrémente un champ entier.

### 2.5 Pub/Sub

Le mécanisme Publish/Subscribe permet à des clients de communiquer en temps réel sans se connaître : un éditeur envoie des messages sur un *canal*, et les abonnés reçoivent les messages de ces canaux.

- `SUBSCRIBE canal` abonne le client au canal ;
- `PUBLISH canal message` envoie un message sur le canal ;
- `PSUBSCRIBE motif` s'abonne à tous les canaux dont le nom correspond à un motif, par exemple `news.*`.

Il n'existe pas de publication vers un utilisateur précis : on publie toujours sur un canal. Les messages ne sont pas stockés : un abonné absent au moment de l'envoi ne le reçoit pas.

### 2.6 Commandes utilitaires

`KEYS *` affiche toutes les clés. Cette commande parcourt toute la base, elle est donc à éviter en production (on lui préfère `SCAN`). Redis propose 16 bases, numérotées de 0 à 15 : on est sur la base 0 par défaut, et `SELECT n` change de base.

### 2.7 Pourquoi Redis est rapide

Lire une donnée sur disque demande de charger un bloc entier de 4096 octets (8 secteurs de 512 octets), même si l'on n'en veut qu'une partie. Le temps d'accès est d'environ 10⁻⁸ s en mémoire contre 10⁻² s sur disque, soit un rapport d'environ 10⁶. Redis évite ce coût en gardant les données en mémoire.

## 3. Partie 2 : MongoDB, base `sample_mflix`

### 3.1 Installation et import

Le serveur se lance avec `./bin/mongod --dbpath ~/mongodb/data --bind_ip 127.0.0.1`. L'archive du serveur ne contient ni `mongorestore` ni `mongosh` : ces outils s'installent séparément (MongoDB Database Tools et mongosh). L'import se fait avec :

```bash
mongorestore --archive=sampledata.archive --port=27017
```

Connexion et vérification :

```javascript
mongosh "mongodb://127.0.0.1:27017/sample_mflix"
show collections
db.movies.countDocuments()
```

La base contient les collections `comments`, `embedded_movies`, `movies`, `sessions`, `theaters` et `users`. La collection `movies` contient 21349 documents.

### 3.2 Requêtes de recherche (`find`)

```javascript
db.movies.find({ year: { $gte: 2015 } }).limit(5)
db.movies.find({ genres: "Comedy" })
db.movies.find({ year: { $gte: 2000, $lte: 2005 } }, { title: 1, year: 1 })
db.movies.find({ genres: { $all: ["Drama", "Romance"] } }, { title: 1, genres: 1 })
db.movies.find({ rated: { $exists: false } }, { title: 1 })
```

Un filtre contient plusieurs conditions combinées par un ET implicite. Un champ tableau comme `genres` matche si un de ses éléments correspond ; `$all` exige que tous les éléments soient présents. `$exists: false` cible les documents où le champ est absent. La projection (second argument) limite les champs affichés.

### 3.3 Agrégation

Le nombre de films par année se calcule en regroupant sur `year`, puis en triant :

```javascript
db.movies.aggregate([
  { $group: { _id: "$year", total: { $sum: 1 } } },
  { $sort: { _id: 1 } }
])
```

Pour la moyenne des notes IMDb par genre, il faut d'abord éclater le tableau `genres` avec `$unwind`, car un film appartient à plusieurs genres :

```javascript
db.movies.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", moyenne_imdb: { $avg: "$imdb.rating" } } },
  { $sort: { moyenne_imdb: 1 } }
])
```

Le même principe s'applique au nombre de films par pays (`countries`) et aux réalisateurs (`directors`). Pour les top 5 réalisateurs, je classe par moyenne des notes IMDb de leurs films, et `$limit` garde les 5 premiers :

```javascript
db.movies.aggregate([
  { $unwind: "$directors" },
  { $group: { _id: "$directors", moyenne: { $avg: "$imdb.rating" } } },
  { $sort: { moyenne: -1 } },
  { $limit: 5 }
])
```

Pour trier les films par note :

```javascript
db.movies.aggregate([
  { $sort: { "imdb.rating": -1 } },
  { $project: { title: 1, "imdb.rating": 1 } }
])
```

Le meilleur film de chaque décennie combine un filtre sur les notes et les années numériques, un calcul de décennie avec `$subtract` et `$mod`, puis un regroupement. Le tri sur la note avant `$group` permet à `$first` de récupérer le meilleur film de chaque groupe :

```javascript
db.movies.aggregate([
  { $match: { "imdb.rating": { $exists: true }, year: { $type: "number" } } },
  { $project: {
      title: 1,
      "imdb.rating": 1,
      decade: { $subtract: ["$year", { $mod: ["$year", 10] }] }
  }},
  { $sort: { "imdb.rating": -1 } },
  { $group: {
      _id: "$decade",
      title: { $first: "$title" },
      maxRating: { $max: "$imdb.rating" }
  }},
  { $sort: { _id: 1 } }
])
```

Certains documents ont `year` stocké en texte, ce qui fait échouer `$mod` : le filtre `$type` les exclut.

### 3.4 Mises à jour

Ajout d'un champ, puis incrément d'un champ imbriqué :

```javascript
db.movies.updateOne({ title: "White Shadows" }, { $set: { etat: "culte" } })
db.movies.updateOne({ title: "White Shadows" }, { $inc: { "imdb.votes": 100 } })
```

Suppression d'un champ sur tous les documents, avec un filtre vide :

```javascript
db.movies.updateMany({}, { $unset: { poster: "" } })
```

Modification du réalisateur, l'exemple du sujet portant sur *Titanic* :

```javascript
db.movies.updateOne({ title: "Titanic" }, { $set: { directors: ["James Cameron"] } })
```

### 3.5 Requêtes sur le texte et les filtres

```javascript
db.movies.find({ title: /^Star/ }, { title: 1 })
db.movies.find(
  { genres: { $type: "array" }, $expr: { $gt: [{ $size: "$genres" }, 2] } },
  { title: 1, genres: 1 }
)
db.movies.find({ directors: "Christopher Nolan" }, { title: 1, year: 1, "imdb.rating": 1 })
```

L'expression régulière `/^Star/` est sensible à la casse. Les films ayant plus de deux genres sont trouvés avec `$expr` et `$size`, qui compare la taille du tableau.

### 3.6 Index

Création, consultation et suppression d'un index sur `year` :

```javascript
db.movies.createIndex({ year: 1 })
db.movies.getIndexes()
db.movies.dropIndex({ year: 1 })
```

La comparaison se fait avec `explain("executionStats")` sur `find({ year: 1995 })` :

**Tableau 3 : Comparaison avec et sans index (`nReturned` = 372 dans les deux cas)**

| Configuration | `totalDocsExamined` | `executionTimeMillis` | Plan |
|---|---|---|---|
| Sans index | 21349 | 35 | `COLLSCAN` |
| Avec index `year_1` | 372 | 2 | `FETCH` sur `IXSCAN` |

Sans index, MongoDB lit les 21349 documents de la collection. Avec l'index, il parcourt les 372 entrées correspondantes puis lit seulement ces 372 documents. Les résultats sont identiques, seul le coût change.

Enfin, l'index composé sur `year` et `imdb.rating` se crée avec :

```javascript
db.movies.createIndex({ year: 1, "imdb.rating": -1 })
```

## 4. Partie 3 : MongoDB, base `lesfilms`

### 4.1 Import et structure

L'import se fait avec l'outil `mongoimport`, fourni avec les Database Tools :

```bash
mongoimport --db lesfilms --collection films --file films.json --jsonArray
```

L'import donne 278 documents, confirmés par `db.films.countDocuments()`. `db.films.findOne()` affiche un document : `title`, `year`, `genre`, `summary`, `country` sont des valeurs simples, tandis que `director` est un sous-document, et `actors` et `grades` sont des tableaux.

### 4.2 Requêtes

**Films d'action.** `db.films.find({ genre: "Action" }, { title: 1 })` renvoie les films d'action. mongosh n'en affiche que 20 par défaut (taper `it` pour la suite). `countDocuments` en compte 36.

**Films d'action produits en France.** Le filtre combine `genre` et `country` : trois films (*L'Homme de Rio*, *Nikita*, *Les tontons flingueurs*). En 1963, seul *Les tontons flingueurs* reste.

**Projections.** `{ grades: 0 }` masque les notes, et `{ grades: 0, _id: 0 }` masque aussi l'identifiant. Pour afficher titres et notes sans identifiant : `{ title: 1, grades: 1, _id: 0 }`.

**Notes supérieures à 10.** Le filtre `"grades.note": { $gt: 10 }` renvoie les films ayant *au moins* une note supérieure à 10 ; les trois films d'action français correspondent.

**Toutes les notes supérieures à 10.** Le filtre `$expr` avec `$min` compare la plus petite note au seuil. Avec un seuil de 10, *Nikita* et *Les tontons flingueurs* passent. Avec un seuil de 40, mentionné dans le sujet, aucun film ne passe.

```javascript
db.films.find(
  { genre: "Action", country: "FR", $expr: { $gt: [{ $min: "$grades.note" }, 10] } },
  { title: 1, "grades.note": 1, _id: 0 }
)
```

**Valeurs distinctes.** `db.films.distinct("genre")` renvoie 22 valeurs. La base mélange libellés français et anglais (*Action*/*Adventure*, *Aventure*/*Adventure*, *Comedy*/*Comédie*), ce qui demanderait une normalisation. `db.films.distinct("grades.grade")` renvoie les lettres de A à F.

**Acteurs.** `db.films.find({ "actors._id": { $in: ["artist:4", "artist:18", "artist:11"] } })` cherche les films joués par au moins un de ces artistes.

**Résumés absents.** `db.films.find({ summary: { $exists: false } })` ne renvoie aucun film : tous ont un résumé.

**Leonardo DiCaprio en 1997.** La condition sur l'acteur utilise `$elemMatch` pour garantir que le prénom et le nom appartiennent au même acteur. Seul *Titanic* correspond.

```javascript
db.films.find(
  { year: 1997, actors: { $elemMatch: { first_name: "Leonardo", last_name: "DiCaprio" } } },
  { title: 1, _id: 0 }
)
```

**Films de 1997 ou avec Leonardo DiCaprio.** Le même filtre combiné avec `$or` renvoie neuf films, dont *Titanic*, *Jackie Brown*, *Inception* et *The Revenant*.

## 5. Conclusion

Ce TP m'a permis de découvrir deux familles NoSQL. Redis, de type clé-valeur, excelle pour les données temporaires et les accès rapides grâce à la mémoire vive. MongoDB, de type documentaire, s'adapte à des données structurées de façon souple, et ses requêtes d'agrégation permettent de calculer des statistiques directement dans la base. Les index montrent l'intérêt de limiter le nombre de documents lus, un gain de l'ordre de 20 fois sur le nombre de documents examinés dans l'exemple étudié
