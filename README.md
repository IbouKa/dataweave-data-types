# DataWeave Data Types — Un Explorateur Pratique avec MuleSoft 4

> *Une application Mule 4 qui expose un endpoint REST pour inspecter chaque type de données DataWeave 2.0 — String, Number, Date, Boolean, Array, Object, Null, et bien d'autres — en un seul appel API.*

---

## Table des matières

1. [Introduction](#introduction)
2. [Qu'est-ce que DataWeave 2.0 ?](#quest-ce-que-dataweave-20-)
3. [Les types de données DataWeave — En profondeur](#les-types-de-données-dataweave--en-profondeur)
4. [Architecture du projet](#architecture-du-projet)
5. [Comment ça fonctionne](#comment-ça-fonctionne)
6. [La transformation DataWeave expliquée](#la-transformation-dataweave-expliquée)
7. [Démarrage rapide](#démarrage-rapide)
8. [Référence API](#référence-api)
9. [Exemple de requête & réponse](#exemple-de-requête--réponse)
10. [Structure du projet](#structure-du-projet)
11. [Stack technique](#stack-technique)

---

## Introduction

Lors de l'apprentissage du développement d'intégrations MuleSoft, l'une des compétences les plus fondamentales à maîtriser est le **système de types de DataWeave**. Contrairement aux langages à typage faible où une variable peut silencieusement changer de nature, DataWeave 2.0 est **fortement typé** — chaque valeur possède un type précis et bien défini, et le moteur d'exécution fait respecter ce contrat.

Ce projet, `dataweave-data-types`, a été conçu comme une **référence vivante** de tous les types scalaires et collections natifs de DataWeave. Il expose un unique endpoint REST qui :

1. Accepte un corps JSON contenant des valeurs de types différents.
2. Inspecte chaque valeur à l'aide de la fonction intégrée `typeOf()`.
3. Retourne une réponse JSON structurée associant chaque valeur à son type DataWeave résolu.

Pensez-y comme à un **inspecteur de types** — envoyez vos données, et l'API vous dit exactement ce que DataWeave y voit.

---

## Qu'est-ce que DataWeave 2.0 ?

**DataWeave** est le langage natif d'expression et de transformation de MuleSoft. Il est livré en tant que moteur de transformation par défaut dans Mule 4 et alimente le composant **Transform Message** dans Anypoint Studio.

Caractéristiques principales :

- **Fonctionnel** — les transformations sont des expressions pures, non des séquences impératives.
- **Fortement typé** — chaque valeur porte un type ; la coercition implicite est minimale.
- **Agnostique au format** — lit et écrit JSON, XML, CSV, Java, fichiers plats, et plus encore.
- **Évaluation paresseuse** — traite les payloads volumineux en streaming sans tout charger en mémoire.

DataWeave remplace MEL (Mule Expression Language) de Mule 3 et constitue la lingua franca de toute transformation de données dans Mule 4.

> 📖 Documentation officielle : [https://docs.mulesoft.com/dataweave/](https://docs.mulesoft.com/dataweave/)

---

## Les types de données DataWeave — En profondeur

DataWeave organise sa hiérarchie de types sous le type racine `Any`. Voici un tour complet de tous les types couverts par ce projet.

### 1. `String`

Le type scalaire le plus courant. Représente des séquences de caractères Unicode, entourées de guillemets doubles.

```dataweave
payload.myString          // "hello world"
typeOf(payload.myString)  // String
```

### 2. `Number`

DataWeave utilise un type `Number` unique pour **à la fois les entiers et les décimaux à précision arbitraire**. Il n'existe pas de type séparé `Integer` ou `Float` — c'est un choix de conception pour éviter les dépassements de capacité et les erreurs de précision.

```dataweave
typeOf(123)                           // Number
typeOf(123.456)                       // Number
typeOf(12341234134123412341234123)     // Number  (précision arbitraire !)
```

> 💡 C'est l'une des caractéristiques les plus importantes de DataWeave : vous ne perdez jamais de précision sur des nombres très grands ou très précis. En interne, il utilise `java.math.BigDecimal`.

### 3. `Date`

Représente une date calendaire sans composante horaire. Format ISO 8601 : `yyyy-MM-dd`.

```dataweave
"2018-12-07" as Date   // Date
```

### 4. `Time`

Représente une heure sans date. Format ISO 8601 : `HH:mm:ss`.

```dataweave
"11:55:56" as Time   // Time
```

### 5. `DateTime`

Combine une date, une heure et un décalage de fuseau horaire. Format ISO 8601 : `yyyy-MM-dd'T'HH:mm:ssXXX`.

```dataweave
"2018-10-01T23:57:59-03:00" as DateTime   // DateTime
```

### 6. `Boolean`

Le classique `true` / `false`. Sensible à la casse en DataWeave.

```dataweave
typeOf(true)    // Boolean
typeOf(false)   // Boolean
```

### 7. `Array`

Une collection ordonnée et indexée à zéro. Les tableaux DataWeave sont **typés par le type de leurs éléments** — un tableau homogène de nombres a le type `Array<Number>`.

```dataweave
typeOf([1, 2, 3, 5, 8])   // Array
```

### 8. `Array` mixte

Lorsqu'un tableau contient des valeurs de types différents, DataWeave élargit le type des éléments à `Any`.

```dataweave
typeOf([1, 2, "blah", { hello: "there" }])   // Array
```

### 9. `Object`

Une collection ordonnée de paires clé-valeur — l'équivalent DataWeave d'un objet JSON. Les clés sont des valeurs de type `Key` (essentiellement des chaînes), et les valeurs peuvent être de n'importe quel type.

```dataweave
typeOf({ innerKey: "innerValue" })   // Object
```

### 10. `Null`

Représente l'absence de valeur. Se propage silencieusement à travers les accès par sélecteur par défaut (les sélecteurs `null` retournent `null` plutôt que de lever une exception).

```dataweave
typeOf(null)   // Null
```

---

## Architecture du projet

```
Client HTTP (Postman / curl)
         │
         │  POST /api/v1/show-data-type
         ▼
┌──────────────────────────────┐
│  HTTP Listener (port 8081)   │
│  Base Path : api/v1          │
└─────────────┬────────────────┘
              │  payload (corps JSON)
              ▼
┌──────────────────────────────┐
│  Transform Message           │
│  (DataWeave 2.0)             │
│                              │
│  • typeOf() sur chaque champ │
│  • Transtypage des dates     │
└─────────────┬────────────────┘
              │  JSON transformé
              ▼
         Réponse HTTP (200 OK)
```

L'intégration est volontairement **minimale** — un seul flow, une seule transformation, zéro dépendance externe — afin de concentrer toute l'attention sur les concepts de types DataWeave.

---

## Comment ça fonctionne

Le flow `data-types` est déclenché par une requête HTTP POST. Le corps JSON entrant devient le **payload** Mule. Le composant Transform Message exécute un script DataWeave 2.0 qui :

1. **Lit** chaque champ nommé depuis le payload (ex. `payload.myString`).
2. **Applique `typeOf()`** pour résoudre le type à l'exécution de chaque valeur.
3. **Transtypes** les valeurs temporelles encodées en chaînes (`myDate`, `myTime`, `myDateTime`) à l'aide de l'opérateur `as` avant d'appeler `typeOf()`.
4. **Retourne** un objet JSON où chaque entrée possède un champ `value` et un champ `type`.

---

## La transformation DataWeave expliquée

```dataweave
%dw 2.0
output json
---
{
  "string": {
    "value": payload.myString,
    "type": typeOf(payload.myString)
  },
  "number": {
    "value": payload.myNumber,
    "type": typeOf(payload.myNumber)
  },
  "floatingPointNumber": {
    "value": payload.myFloatingPointNumber,
    "type": typeOf(payload.myFloatingPointNumber)
  },
  "veryBigNumber": {
    "value": payload.myVeryBigNumber,
    "type": typeOf(payload.myVeryBigNumber)
  },
  "date": {
    "value": payload.myDate,
    "type": typeOf(payload.myDate as Date)
  },
  "time": {
    "value": payload.myTime,
    "type": typeOf(payload.myTime as Time)
  },
  "dateTime": {
    "value": payload.myDateTime,
    "type": typeOf(payload.myDateTime as DateTime)
  },
  "boolean": {
    "value": payload.myBoolean,
    "type": typeOf(payload.myBoolean)
  },
  "array": {
    "value": payload.myArray,
    "type": typeOf(payload.myArray)
  },
  "mixedArray": {
    "value": payload.myMixedArray,
    "type": typeOf(payload.myMixedArray)
  },
  "objectKeyValuePair": {
    "value": payload.myObjectKeyValuePair,
    "type": typeOf(payload.myObjectKeyValuePair)
  },
  "null": {
    "value": payload.myNull,
    "type": typeOf(payload.myNull)
  }
}
```

### Fonctions et opérateurs clés

| Fonction / Opérateur | Rôle |
|---|---|
| `typeOf(valeur)` | Retourne le type DataWeave d'une valeur sous forme d'objet `Type` |
| `valeur as Date` | Transtypes une `String` vers le type scalaire `Date` |
| `valeur as Time` | Transtypes une `String` vers le type scalaire `Time` |
| `valeur as DateTime` | Transtypes une `String` vers le type scalaire `DateTime` |

> ⚠️ Sans le transtypage `as`, une chaîne de date comme `"2018-12-07"` serait de type `String`, pas `Date`. Le transtypage est ce qui indique à DataWeave d'interpréter le format sous-jacent.

---

## Démarrage rapide

### Prérequis

| Outil | Version |
|---|---|
| Anypoint Studio | 7.x ou supérieur |
| Mule Runtime | 4.4+ |
| JDK Java | 8 ou 17 |

### Lancer en local

1. **Cloner le dépôt**

   ```bash
   git clone <url-du-dépôt>
   cd dataweave-data-types
   ```

2. **Importer dans Anypoint Studio**

   Aller dans **File → Import → Anypoint Studio → Mule Project from File System** et pointer vers la racine du projet.

3. **Lancer l'application**

   Clic droit sur le projet → **Run As → Mule Application**.

   L'application démarre sur `http://0.0.0.0:8081`.

4. **Tester avec curl ou Postman**

   Envoyer le payload exemple (voir [Exemple de requête & réponse](#exemple-de-requête--réponse) ci-dessous).

---

## Référence API

### `POST /api/v1/show-data-type`

Accepte un corps JSON contenant des valeurs typées et retourne le type DataWeave résolu pour chaque champ.

| Propriété | Valeur |
|---|---|
| **Méthode** | `POST` |
| **Chemin** | `/api/v1/show-data-type` |
| **Port** | `8081` |
| **Content-Type** | `application/json` |
| **Accept** | `application/json` |

---

## Exemple de requête & réponse

### Corps de la requête

```json
{
  "myString": "hello world",
  "myNumber": 123,
  "myFloatingPointNumber": 123.456,
  "myVeryBigNumber": 12341234134123412341234123,
  "myDate": "2018-12-07",
  "myTime": "11:55:56",
  "myDateTime": "2018-10-01T23:57:59-03:00",
  "myBoolean": true,
  "myArray": [1, 2, 3, 5, 8],
  "myMixedArray": [1, 2, "blah", { "hello": "there" }],
  "myObjectKeyValuePair": { "innerKey": "innerValue" },
  "myNull": null
}
```

### Commande curl

```bash
curl -X POST http://localhost:8081/api/v1/show-data-type \
  -H "Content-Type: application/json" \
  -d '{
    "myString": "hello world",
    "myNumber": 123,
    "myFloatingPointNumber": 123.456,
    "myVeryBigNumber": 12341234134123412341234123,
    "myDate": "2018-12-07",
    "myTime": "11:55:56",
    "myDateTime": "2018-10-01T23:57:59-03:00",
    "myBoolean": true,
    "myArray": [1, 2, 3, 5, 8],
    "myMixedArray": [1, 2, "blah", { "hello": "there" }],
    "myObjectKeyValuePair": { "innerKey": "innerValue" },
    "myNull": null
  }'
```

### Corps de la réponse (200 OK)

```json
{
  "string": {
    "value": "hello world",
    "type": "String"
  },
  "number": {
    "value": 123,
    "type": "Number"
  },
  "floatingPointNumber": {
    "value": 123.456,
    "type": "Number"
  },
  "veryBigNumber": {
    "value": 12341234134123412341234123,
    "type": "Number"
  },
  "date": {
    "value": "2018-12-07",
    "type": "Date"
  },
  "time": {
    "value": "11:55:56",
    "type": "Time"
  },
  "dateTime": {
    "value": "2018-10-01T23:57:59-03:00",
    "type": "DateTime"
  },
  "boolean": {
    "value": true,
    "type": "Boolean"
  },
  "array": {
    "value": [1, 2, 3, 5, 8],
    "type": "Array"
  },
  "mixedArray": {
    "value": [1, 2, "blah", { "hello": "there" }],
    "type": "Array"
  },
  "objectKeyValuePair": {
    "value": { "innerKey": "innerValue" },
    "type": "Object"
  },
  "null": {
    "value": null,
    "type": "Null"
  }
}
```

> 💡 Remarquez que `123` (entier) et `123.456` (nombre à virgule) sont tous les deux résolus en `Number` — DataWeave ne fait pas de distinction entre les deux. Ce type numérique unifié est l'un des choix de conception les plus importants de DataWeave pour garantir une arithmétique sans perte de précision.

---

## Structure du projet

```
dataweave-data-types/
├── src/
│   ├── main/
│   │   ├── mule/
│   │   │   ├── dataweave-data-types.xml   # Flow principal (Listener HTTP + Transform)
│   │   │   └── global-configs.xml         # Configurations globales des connecteurs
│   │   └── resources/
│   │       ├── application-types.xml      # Déclarations de types applicatifs personnalisés
│   │       ├── log4j2.xml                 # Configuration des logs
│   │       └── examples/
│   │           └── dataweave data types.json  # Payload exemple pour les tests
│   └── test/
│       ├── munit/                         # Suites de tests MUnit (à venir)
│       └── resources/
│           └── log4j2-test.xml            # Configuration des logs de test
├── mule-artifact.json                     # Descripteur de l'artefact Mule
├── pom.xml                                # Configuration de build Maven
└── README.md
```

---

## Stack technique

| Couche | Technologie |
|---|---|
| **Runtime** | Mule 4 (MuleSoft) |
| **Langage de transformation** | DataWeave 2.0 |
| **Transport** | Connecteur HTTP Mule |
| **Outil de build** | Apache Maven |
| **IDE** | Anypoint Studio 7 / Anypoint Code Builder |
| **Style API** | REST (versionnée en `/api/v1`) |

---

## Et ensuite ?

Ce projet fait partie d'une série progressive d'exercices pratiques MuleSoft :

- 🔗 [`dataweave-basic-transformation`](../dataweave-basic-transformation) — Sélecteurs, mapping de champs et conversion de formats
- 🔗 [`mule-event-demo`](../mule-event-demo) — Plongée dans le modèle Mule Event (payload, attributs, variables)
- 🔗 [`account-oracle-sapi`](../account-oracle-sapi) — Couche API Système connectée à Oracle DB

---

## Références

- [Référence des types DataWeave 2.0](https://docs.mulesoft.com/dataweave/latest/dataweave-type-system)
- [Référence de la fonction typeOf()](https://docs.mulesoft.com/dataweave/latest/dw-core-functions-typeof)
- [Table de coercition de types DataWeave](https://docs.mulesoft.com/dataweave/latest/dataweave-type-coercion-table)
- [Accueil de la documentation MuleSoft](https://docs.mulesoft.com/general/)

---

*Réalisé dans le cadre du cours **MuleSoft 4.X — Guide Complet Pour Débutants — Projets Pratiques**.*
