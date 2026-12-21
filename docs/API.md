# Sage Bridge / Sage-C API — référence de l'API

Version de l'API : **v2** · Source : Référence intégrée (code du service au 2026-12-19, commit f4fe626) · 113 opérations.

## Utilisation

- **URL de base** : `http://127.0.0.1:5080` (service sage-c installé sur le serveur Sage ; via le tunnel, l'URL du relais).
- **Authentification** : en-tête `X-Bridge-Key: <clé API>` sur toutes les routes `/api/*` si une clé est définie dans Sage-C Manager (Réseau & sécurité). `/`, `/ping`, `/health` et `/swagger` restent publics.
- **Format** : JSON (UTF-8). Erreurs : `{ "error": true, "code": "…", "message": "…" }`.
- **Documentation interactive** : `/swagger` ; spécification OpenAPI : `/swagger/v1/swagger.json`.

## Sommaire

- [Achats](#achats) (10)
- [Analytique](#analytique) (1)
- [Articles](#articles) (8)
- [Budgets](#budgets) (1)
- [Clients](#clients) (14)
- [Comptabilite](#comptabilite) (4)
- [Comptabilité](#comptabilit-) (9)
- [Devis](#devis) (1)
- [Documents](#documents) (12)
- [Dépôts et stock](#d-p-ts-et-stock) (7)
- [Familles](#familles) (5)
- [Fournisseurs](#fournisseurs) (11)
- [Inventaires](#inventaires) (2)
- [Lettrages](#lettrages) (3)
- [Rapprochements](#rapprochements) (2)
- [Règlements](#r-glements) (2)
- [SQL](#sql) (5)
- [Tarifs](#tarifs) (2)
- [Taxes](#taxes) (1)
- [Transformations](#transformations) (1)
- [Système](#syst-me) (12)

## Achats

### `GET /api/achats`

Liste des pièces d'achat (F_DOCENTETE, DO_Domaine=1)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `docType` | query | string | non | — |
| `search` | query | string | non | — |
| `tiers` | query | string | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/achats" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/achats`

Créer un document d'achat (demande, commande, réception, facture…)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateAchatRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `fournisseurNumero` | string | non | oui | — |
| `lignes` | liste de DocumentLine | non | oui | — |
| `lignes[].referenceArticle` | string | non | oui | — |
| `lignes[].quantite` | number (double) | non | non | — |
| `lignes[].prixUnitaire` | number (double) | non | oui | — |
| `lignes[].designation` | string | non | oui | — |
| `lignes[].remise` | number (double) | non | oui | — |
| `lignes[].codeTaxe` | string | non | oui | — |
| `docType` | string | non | oui | — |
| `reference` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `statut` | integer (int32) | non | oui | — |

```json
{
  "fournisseurNumero": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "docType": "string",
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/achats" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "fournisseurNumero": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "docType": "string",
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}'
```

### `GET /api/achats/{type}/{piece}`

Relire une pièce d'achat complète (valorisée par l'OM)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/achats/<type>/<piece>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/achats/{type}/{piece}`

Modifier l'en-tête d'une pièce d'achat (référence, date)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateDocumentRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `reference` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `statut` | integer (int32) | non | oui | — |

```json
{
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/achats/<type>/<piece>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}'
```

### `DELETE /api/achats/{type}/{piece}`

Supprimer une pièce d'achat entière

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/achats/<type>/<piece>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/achats/{type}/{piece}/historique`

Filiation amont/aval de la pièce d'achat

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/achats/<type>/<piece>/historique" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/achats/{type}/{piece}/lignes`

Ajouter des lignes à une pièce d'achat existante

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Corps de la requête (obligatoire) — `AddAchatLinesRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `docType` | string | non | oui | — |
| `piece` | string | non | oui | — |
| `lignes` | liste de DocumentLine | non | oui | — |
| `lignes[].referenceArticle` | string | non | oui | — |
| `lignes[].quantite` | number (double) | non | non | — |
| `lignes[].prixUnitaire` | number (double) | non | oui | — |
| `lignes[].designation` | string | non | oui | — |
| `lignes[].remise` | number (double) | non | oui | — |
| `lignes[].codeTaxe` | string | non | oui | — |

```json
{
  "docType": "string",
  "piece": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/achats/<type>/<piece>/lignes" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "docType": "string",
  "piece": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ]
}'
```

### `DELETE /api/achats/{type}/{piece}/lignes/{numero}`

Supprimer une ligne d'une pièce d'achat

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |
| `numero` | path | integer (int32) | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/achats/<type>/<piece>/lignes/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/achats/{type}/{piece}/pdf`

Télécharger la pièce d'achat en PDF

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |
| `envelope` | query | boolean | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/achats/<type>/<piece>/pdf" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/achats/{type}/{piece}/transform`

Transformer une pièce d'achat

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Corps de la requête (obligatoire) — `TransformDocumentRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `targetDocType` | string | non | oui | — |
| `mode` | string | non | oui | — |
| `lignes` | liste de TransformLineSelection | non | oui | — |
| `lignes[].numero` | integer (int32) | non | non | — |
| `lignes[].quantite` | number (double) | non | oui | — |

```json
{
  "targetDocType": "string",
  "mode": "string",
  "lignes": [
    {
      "numero": 0,
      "quantite": 0.0
    }
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/achats/<type>/<piece>/transform" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "targetDocType": "string",
  "mode": "string",
  "lignes": [
    {
      "numero": 0,
      "quantite": 0.0
    }
  ]
}'
```

## Analytique

### `GET /api/analytique`

Écritures analytiques et budgets si les tables existent

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/analytique" \
  -H "X-Bridge-Key: <clé API>"
```

## Articles

### `GET /api/articles`

Liste articles (FactoryArticle OM prioritaire)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/articles" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/articles`

Créer un article

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateArticleRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `designation` | string | non | oui | — |
| `reference` | string | non | oui | — |
| `prixVente` | number (double) | non | oui | — |
| `famille` | string | non | oui | — |
| `unite` | string | non | oui | — |
| `nature` | string | non | oui | — |
| `typeArticle` | string | non | oui | — |
| `suiviStock` | string | non | oui | — |
| `prixAchat` | number (double) | non | oui | — |
| `prixRevient` | number (double) | non | oui | — |
| `coefficient` | number (double) | non | oui | — |

```json
{
  "designation": "string",
  "reference": "string",
  "prixVente": 0.0,
  "famille": "string",
  "unite": "string",
  "nature": "string",
  "typeArticle": "string",
  "suiviStock": "string",
  "prixAchat": 0.0,
  "prixRevient": 0.0,
  "coefficient": 0.0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/articles" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "designation": "string",
  "reference": "string",
  "prixVente": 0.0,
  "famille": "string",
  "unite": "string",
  "nature": "string",
  "typeArticle": "string",
  "suiviStock": "string",
  "prixAchat": 0.0,
  "prixRevient": 0.0,
  "coefficient": 0.0
}'
```

### `GET /api/articles/{reference}`

Détail article par AR_Ref (OM prioritaire)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/articles/<reference>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/articles/{reference}`

Modifier un article

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateArticleRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `reference` | string | non | oui | — |
| `designation` | string | non | oui | — |
| `prixVente` | number (double) | non | oui | — |
| `famille` | string | non | oui | — |
| `unite` | string | non | oui | — |
| `prixAchat` | number (double) | non | oui | — |
| `prixRevient` | number (double) | non | oui | — |
| `coefficient` | number (double) | non | oui | — |

```json
{
  "reference": "string",
  "designation": "string",
  "prixVente": 0.0,
  "famille": "string",
  "unite": "string",
  "prixAchat": 0.0,
  "prixRevient": 0.0,
  "coefficient": 0.0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/articles/<reference>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "reference": "string",
  "designation": "string",
  "prixVente": 0.0,
  "famille": "string",
  "unite": "string",
  "prixAchat": 0.0,
  "prixRevient": 0.0,
  "coefficient": 0.0
}'
```

### `DELETE /api/articles/{reference}`

Supprimer un article

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/articles/<reference>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/articles/{reference}/stock`

Niveaux de stock d'un article (?depot=)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |
| `depot` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/articles/<reference>/stock" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/articles/{reference}/tarifs`

Tarifs par catégorie d'un article

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/articles/<reference>/tarifs" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/articles/{reference}/tarifs`

Modifier les tarifs par catégorie d'un article

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateArticleTarifsRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `reference` | string | non | oui | — |
| `tarifs` | liste de ArticleTarifInput | non | oui | — |
| `tarifs[].categorie` | integer (int32) | non | oui | — |
| `tarifs[].prix` | number (double) | non | oui | — |
| `tarifs[].coefficient` | number (double) | non | oui | — |
| `tarifs[].remise` | number (double) | non | oui | — |
| `tarifs[].intitule` | string | non | oui | — |

```json
{
  "reference": "string",
  "tarifs": [
    {
      "categorie": 0,
      "prix": 0.0,
      "coefficient": 0.0,
      "remise": 0.0,
      "intitule": "string"
    }
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/articles/<reference>/tarifs" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "reference": "string",
  "tarifs": [
    {
      "categorie": 0,
      "prix": 0.0,
      "coefficient": 0.0,
      "remise": 0.0,
      "intitule": "string"
    }
  ]
}'
```

## Budgets

### `GET /api/budgets`

Budgets F_BUDGET filtrés par année / intervalle de dates / recherche

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `year` | query | integer (int32) | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |
| `search` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/budgets" \
  -H "X-Bridge-Key: <clé API>"
```

## Clients

### `GET /api/clients`

Liste clients (Objets Métiers prioritaire)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `search` | query | string | non | — |
| `ville` | query | string | non | — |
| `actif` | query | boolean | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/clients`

Créer un client

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateClientRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `intitule` | string | non | oui | — |
| `numero` | string | non | oui | — |
| `email` | string | non | oui | — |
| `telephone` | string | non | oui | — |
| `adresse` | string | non | oui | — |
| `complement` | string | non | oui | — |
| `codePostal` | string | non | oui | — |
| `ville` | string | non | oui | — |
| `pays` | string | non | oui | — |
| `telecopie` | string | non | oui | — |
| `commentaire` | string | non | oui | — |
| `qualite` | string | non | oui | — |
| `sommeil` | boolean | non | oui | — |
| `plafondCredit` | number (double) | non | oui | — |

```json
{
  "intitule": "string",
  "numero": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false,
  "plafondCredit": 0.0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/clients" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "intitule": "string",
  "numero": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false,
  "plafondCredit": 0.0
}'
```

### `GET /api/clients/{numero}`

Fiche client par numéro (OM ; enrichissement SQL seulement si connecté)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/clients/{numero}`

Modifier un client

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateClientRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `numero` | string | non | oui | — |
| `intitule` | string | non | oui | — |
| `email` | string | non | oui | — |
| `telephone` | string | non | oui | — |
| `adresse` | string | non | oui | — |
| `complement` | string | non | oui | — |
| `codePostal` | string | non | oui | — |
| `ville` | string | non | oui | — |
| `pays` | string | non | oui | — |
| `telecopie` | string | non | oui | — |
| `commentaire` | string | non | oui | — |
| `qualite` | string | non | oui | — |
| `sommeil` | boolean | non | oui | — |
| `plafondCredit` | number (double) | non | oui | — |

```json
{
  "numero": "string",
  "intitule": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false,
  "plafondCredit": 0.0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/clients/<numero>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "numero": "string",
  "intitule": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false,
  "plafondCredit": 0.0
}'
```

### `DELETE /api/clients/{numero}`

Supprimer un client

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/clients/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/clients/{numero}/activate`

Sortir le client du sommeil (CT_Sommeil)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/clients/<numero>/activate" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/clients/{numero}/contacts`

Contacts du client (F_CONTACTT)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>/contacts" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/clients/{numero}/contacts`

Créer un contact client — toujours 501

*Catégorie : Écriture · Prérequis : unsupported*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/clients/<numero>/contacts" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/clients/{numero}/deactivate`

Mettre le client en sommeil (CT_Sommeil)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/clients/<numero>/deactivate" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/clients/{numero}/documents`

Pièces de vente du client (F_DOCENTETE)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |
| `docType` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>/documents" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/clients/{numero}/ecritures`

Écritures comptables du client

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>/ecritures" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/clients/{numero}/encours`

Encours/limite/blocage (CT_Sv*)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>/encours" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/clients/{numero}/historique`

Historique consolidé (encours OM + docs/écritures SQL si dispo)

*Catégorie : Lecture · Prérequis : aucun prérequis*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>/historique" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/clients/{numero}/solde`

Solde du client

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/clients/<numero>/solde" \
  -H "X-Bridge-Key: <clé API>"
```

## Comptabilite

### `GET /api/comptabilite/budgets`

Alias budgets (année, dateFrom, dateTo, search)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `year` | query | integer (int32) | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |
| `search` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/comptabilite/budgets" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/comptabilite/etats`

Grand livre, balance, balance âgée

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `kind` | query | string | non | — |
| `compte` | query | string | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |
| `type` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/comptabilite/etats" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/comptabilite/modules`

Sonde analytique, immos, lots, banque

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `kind` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/comptabilite/modules" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/comptabilite/rapprochement`

Pointage bancaire

*Catégorie : Écriture · Prérequis : sql*

Corps de la requête (obligatoire) — `PointerRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `ecNos` | liste de integer (int32) | non | oui | — |
| `pointe` | boolean | non | oui | — |

```json
{
  "ecNos": [
    0
  ],
  "pointe": false
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/comptabilite/rapprochement" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "ecNos": [
    0
  ],
  "pointe": false
}'
```

## Comptabilité

### `GET /api/ecritures`

Liste des écritures comptables (F_ECRITUREC)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `journal` | query | string | non | — |
| `compteGeneral` | query | string | non | — |
| `compteTiers` | query | string | non | — |
| `piece` | query | string | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/ecritures" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/ecritures`

Créer une écriture comptable équilibrée (F_ECRITUREC)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateEcritureRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `journal` | string | non | oui | — |
| `lignes` | liste de EcritureLigne | non | oui | — |
| `lignes[].compteGeneral` | string | non | oui | — |
| `lignes[].sens` | string | non | oui | — |
| `lignes[].montant` | number (double) | non | non | — |
| `lignes[].compteTiers` | string | non | oui | — |
| `lignes[].libelle` | string | non | oui | — |
| `lignes[].piece` | string | non | oui | — |
| `lignes[].devise` | string | non | oui | — |
| `lignes[].montantDevise` | number (double) | non | oui | — |
| `lignes[].codeTaxe` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `piece` | string | non | oui | — |
| `reference` | string | non | oui | — |
| `libelle` | string | non | oui | — |

```json
{
  "journal": "string",
  "lignes": [
    {
      "compteGeneral": "string",
      "sens": "string",
      "montant": 0.0,
      "compteTiers": "string",
      "libelle": "string",
      "piece": "string",
      "devise": "string",
      "montantDevise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "date": "2026-01-31T00:00:00",
  "piece": "string",
  "reference": "string",
  "libelle": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/ecritures" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "journal": "string",
  "lignes": [
    {
      "compteGeneral": "string",
      "sens": "string",
      "montant": 0.0,
      "compteTiers": "string",
      "libelle": "string",
      "piece": "string",
      "devise": "string",
      "montantDevise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "date": "2026-01-31T00:00:00",
  "piece": "string",
  "reference": "string",
  "libelle": "string"
}'
```

### `PUT /api/ecritures/{ecNo}`

Modifier une écriture comptable (par EC_No)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `ecNo` | path | integer (int32) | oui | — |

Corps de la requête (obligatoire) — `UpdateEcritureRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `ecNo` | integer (int32) | non | non | — |
| `montant` | number (double) | non | oui | — |
| `sens` | string | non | oui | — |
| `libelle` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |

```json
{
  "ecNo": 0,
  "montant": 0.0,
  "sens": "string",
  "libelle": "string",
  "date": "2026-01-31T00:00:00"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/ecritures/<ecNo>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "ecNo": 0,
  "montant": 0.0,
  "sens": "string",
  "libelle": "string",
  "date": "2026-01-31T00:00:00"
}'
```

### `DELETE /api/ecritures/{ecNo}`

Supprimer une écriture comptable (par EC_No)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `ecNo` | path | integer (int32) | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/ecritures/<ecNo>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/journaux`

Liste des journaux comptables (F_JOURNAUX)

*Catégorie : Lecture · Prérequis : om*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/journaux" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/journaux`

Créer un journal

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateJournalRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `numero` | string | non | oui | — |
| `intitule` | string | non | oui | — |
| `type` | string | non | oui | — |

```json
{
  "numero": "string",
  "intitule": "string",
  "type": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/journaux" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "numero": "string",
  "intitule": "string",
  "type": "string"
}'
```

### `GET /api/journaux/{numero}`

Fiche journal par numéro

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/journaux/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/journaux/{numero}`

Modifier un journal

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateJournalRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `numero` | string | non | oui | — |
| `intitule` | string | non | oui | — |
| `type` | string | non | oui | — |

```json
{
  "numero": "string",
  "intitule": "string",
  "type": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/journaux/<numero>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "numero": "string",
  "intitule": "string",
  "type": "string"
}'
```

### `DELETE /api/journaux/{numero}`

Supprimer un journal

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/journaux/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

## Devis

### `POST /api/devis`

Créer un devis (raccourci historique)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateDevisRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `clientNumero` | string | non | oui | — |
| `lignes` | liste de DocumentLine | non | oui | — |
| `lignes[].referenceArticle` | string | non | oui | — |
| `lignes[].quantite` | number (double) | non | non | — |
| `lignes[].prixUnitaire` | number (double) | non | oui | — |
| `lignes[].designation` | string | non | oui | — |
| `lignes[].remise` | number (double) | non | oui | — |
| `lignes[].codeTaxe` | string | non | oui | — |
| `docType` | string | non | oui | — |
| `reference` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `statut` | integer (int32) | non | oui | — |

```json
{
  "clientNumero": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "docType": "string",
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/devis" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "clientNumero": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "docType": "string",
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}'
```

## Documents

### `GET /api/documents`

Liste des pièces de vente (F_DOCENTETE)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `docType` | query | string | non | — |
| `search` | query | string | non | — |
| `tiers` | query | string | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/documents" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/documents`

Créer un document de vente (devis, commande, facture…)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateDevisRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `clientNumero` | string | non | oui | — |
| `lignes` | liste de DocumentLine | non | oui | — |
| `lignes[].referenceArticle` | string | non | oui | — |
| `lignes[].quantite` | number (double) | non | non | — |
| `lignes[].prixUnitaire` | number (double) | non | oui | — |
| `lignes[].designation` | string | non | oui | — |
| `lignes[].remise` | number (double) | non | oui | — |
| `lignes[].codeTaxe` | string | non | oui | — |
| `docType` | string | non | oui | — |
| `reference` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `statut` | integer (int32) | non | oui | — |

```json
{
  "clientNumero": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "docType": "string",
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/documents" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "clientNumero": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ],
  "docType": "string",
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}'
```

### `GET /api/documents/schema`

Schémas d'enregistrement, tous types de document

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/documents/schema" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/documents/schema/{type}`

Schéma d'un type de document

*Catégorie : Système · Prérequis : aucun prérequis*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/documents/schema/<type>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/documents/{type}/{piece}`

Relire une pièce complète (valorisée par l'OM)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/documents/<type>/<piece>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/documents/{type}/{piece}`

Modifier l'en-tête d'une pièce (référence, date)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateDocumentRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `reference` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `statut` | integer (int32) | non | oui | — |

```json
{
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/documents/<type>/<piece>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "reference": "string",
  "date": "2026-01-31T00:00:00",
  "statut": 0
}'
```

### `DELETE /api/documents/{type}/{piece}`

Supprimer une pièce entière

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/documents/<type>/<piece>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/documents/{type}/{piece}/historique`

Filiation amont/aval de la pièce (devis→…→facture)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/documents/<type>/<piece>/historique" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/documents/{type}/{piece}/lignes`

Ajouter des lignes à une pièce existante

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Corps de la requête (obligatoire) — `AddDocumentLinesRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `docType` | string | non | oui | — |
| `piece` | string | non | oui | — |
| `lignes` | liste de DocumentLine | non | oui | — |
| `lignes[].referenceArticle` | string | non | oui | — |
| `lignes[].quantite` | number (double) | non | non | — |
| `lignes[].prixUnitaire` | number (double) | non | oui | — |
| `lignes[].designation` | string | non | oui | — |
| `lignes[].remise` | number (double) | non | oui | — |
| `lignes[].codeTaxe` | string | non | oui | — |

```json
{
  "docType": "string",
  "piece": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/documents/<type>/<piece>/lignes" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "docType": "string",
  "piece": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0,
      "designation": "string",
      "remise": 0.0,
      "codeTaxe": "string"
    }
  ]
}'
```

### `DELETE /api/documents/{type}/{piece}/lignes/{numero}`

Supprimer une ligne d'une pièce

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |
| `numero` | path | integer (int32) | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/documents/<type>/<piece>/lignes/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/documents/{type}/{piece}/pdf`

Télécharger la pièce de vente en PDF

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |
| `envelope` | query | boolean | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/documents/<type>/<piece>/pdf" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/documents/{type}/{piece}/transform`

Transformer une pièce de vente (devis→commande→BL→facture)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `type` | path | string | oui | — |
| `piece` | path | string | oui | — |

Corps de la requête (obligatoire) — `TransformDocumentRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `targetDocType` | string | non | oui | — |
| `mode` | string | non | oui | — |
| `lignes` | liste de TransformLineSelection | non | oui | — |
| `lignes[].numero` | integer (int32) | non | non | — |
| `lignes[].quantite` | number (double) | non | oui | — |

```json
{
  "targetDocType": "string",
  "mode": "string",
  "lignes": [
    {
      "numero": 0,
      "quantite": 0.0
    }
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/documents/<type>/<piece>/transform" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "targetDocType": "string",
  "mode": "string",
  "lignes": [
    {
      "numero": 0,
      "quantite": 0.0
    }
  ]
}'
```

## Dépôts et stock

### `GET /api/depots`

Liste des dépôts de stock

*Catégorie : Lecture · Prérequis : om*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/depots" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/depots`

Créer un dépôt de stock

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateDepotRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `code` | string | non | oui | — |
| `intitule` | string | non | oui | — |

```json
{
  "code": "string",
  "intitule": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/depots" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "code": "string",
  "intitule": "string"
}'
```

### `GET /api/stock`

Liste des stocks (F_ARTSTOCK)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `search` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/stock" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/stock/disponibilite`

Disponibilité pour une liste de lignes (SQL, repli OM si SQL désactivé)

*Catégorie : Lecture · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/stock/disponibilite" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/stock/inventaire`

Lignes de stock pour comptage

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `search` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/stock/inventaire" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/stock/mouvements`

Créer un mouvement de stock (entrée/sortie/virement)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateMouvementStockRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `type` | string | non | oui | — |
| `lignes` | liste de MouvementStockLigne | non | oui | — |
| `lignes[].referenceArticle` | string | non | oui | — |
| `lignes[].quantite` | number (double) | non | non | — |
| `lignes[].prixUnitaire` | number (double) | non | oui | — |
| `depot` | string | non | oui | — |
| `depotDestination` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `reference` | string | non | oui | — |

```json
{
  "type": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0
    }
  ],
  "depot": "string",
  "depotDestination": "string",
  "date": "2026-01-31T00:00:00",
  "reference": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/stock/mouvements" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "type": "string",
  "lignes": [
    {
      "referenceArticle": "string",
      "quantite": 0.0,
      "prixUnitaire": 0.0
    }
  ],
  "depot": "string",
  "depotDestination": "string",
  "date": "2026-01-31T00:00:00",
  "reference": "string"
}'
```

### `GET /api/stock/{reference}/depots`

Stock par dépôt d'un article (SQL, repli OM si SQL désactivé)

*Catégorie : Lecture · Prérequis : aucun prérequis*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `reference` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/stock/<reference>/depots" \
  -H "X-Bridge-Key: <clé API>"
```

## Familles

### `GET /api/familles`

Liste des familles d'article (F_FAMILLE)

*Catégorie : Lecture · Prérequis : om*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/familles" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/familles`

Créer une famille

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateFamilleRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `code` | string | non | oui | — |
| `intitule` | string | non | oui | — |
| `type` | string | non | oui | — |

```json
{
  "code": "string",
  "intitule": "string",
  "type": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/familles" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "code": "string",
  "intitule": "string",
  "type": "string"
}'
```

### `GET /api/familles/{code}`

Fiche famille par code

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `code` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/familles/<code>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/familles/{code}`

Modifier une famille

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `code` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateFamilleRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `code` | string | non | oui | — |
| `intitule` | string | non | oui | — |
| `type` | string | non | oui | — |

```json
{
  "code": "string",
  "intitule": "string",
  "type": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/familles/<code>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "code": "string",
  "intitule": "string",
  "type": "string"
}'
```

### `DELETE /api/familles/{code}`

Supprimer une famille

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `code` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/familles/<code>" \
  -H "X-Bridge-Key: <clé API>"
```

## Fournisseurs

### `GET /api/fournisseurs`

Liste fournisseurs (Objets Métiers, ou SQL si filtres fournis)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `search` | query | string | non | — |
| `ville` | query | string | non | — |
| `actif` | query | boolean | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/fournisseurs" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/fournisseurs`

Créer un fournisseur

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateFournisseurRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `intitule` | string | non | oui | — |
| `numero` | string | non | oui | — |
| `email` | string | non | oui | — |
| `telephone` | string | non | oui | — |
| `adresse` | string | non | oui | — |
| `complement` | string | non | oui | — |
| `codePostal` | string | non | oui | — |
| `ville` | string | non | oui | — |
| `pays` | string | non | oui | — |
| `telecopie` | string | non | oui | — |
| `commentaire` | string | non | oui | — |
| `qualite` | string | non | oui | — |
| `sommeil` | boolean | non | oui | — |

```json
{
  "intitule": "string",
  "numero": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/fournisseurs" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "intitule": "string",
  "numero": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false
}'
```

### `GET /api/fournisseurs/{numero}`

Fiche fournisseur par numéro (OM + enrichissement SQL)

*Catégorie : Lecture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/fournisseurs/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `PUT /api/fournisseurs/{numero}`

Modifier un fournisseur

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Corps de la requête (obligatoire) — `UpdateFournisseurRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `numero` | string | non | oui | — |
| `intitule` | string | non | oui | — |
| `email` | string | non | oui | — |
| `telephone` | string | non | oui | — |
| `adresse` | string | non | oui | — |
| `complement` | string | non | oui | — |
| `codePostal` | string | non | oui | — |
| `ville` | string | non | oui | — |
| `pays` | string | non | oui | — |
| `telecopie` | string | non | oui | — |
| `commentaire` | string | non | oui | — |
| `qualite` | string | non | oui | — |
| `sommeil` | boolean | non | oui | — |

```json
{
  "numero": "string",
  "intitule": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X PUT "http://127.0.0.1:5080/api/fournisseurs/<numero>" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "numero": "string",
  "intitule": "string",
  "email": "string",
  "telephone": "string",
  "adresse": "string",
  "complement": "string",
  "codePostal": "string",
  "ville": "string",
  "pays": "string",
  "telecopie": "string",
  "commentaire": "string",
  "qualite": "string",
  "sommeil": false
}'
```

### `DELETE /api/fournisseurs/{numero}`

Supprimer un fournisseur

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/fournisseurs/<numero>" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/fournisseurs/{numero}/activate`

Sortir le fournisseur du sommeil (CT_Sommeil)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/fournisseurs/<numero>/activate" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/fournisseurs/{numero}/contacts`

Contacts du fournisseur (F_CONTACTT)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/fournisseurs/<numero>/contacts" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/fournisseurs/{numero}/deactivate`

Mettre le fournisseur en sommeil (CT_Sommeil)

*Catégorie : Écriture · Prérequis : om*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/fournisseurs/<numero>/deactivate" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/fournisseurs/{numero}/documents`

Pièces d'achat du fournisseur (F_DOCENTETE)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |
| `docType` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/fournisseurs/<numero>/documents" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/fournisseurs/{numero}/ecritures`

Écritures comptables du fournisseur

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/fournisseurs/<numero>/ecritures" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/fournisseurs/{numero}/historique`

Historique consolidé (docs/écritures SQL si dispo)

*Catégorie : Lecture · Prérequis : aucun prérequis*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `numero` | path | string | oui | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |
| `dateFrom` | query | string | non | — |
| `dateTo` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/fournisseurs/<numero>/historique" \
  -H "X-Bridge-Key: <clé API>"
```

## Inventaires

### `GET /api/inventaires`

Stock pour inventaire (F_ARTSTOCK)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `search` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/inventaires" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/inventaires`

Écart d'inventaire : utiliser POST /api/stock/mouvements

*Catégorie : Écriture · Prérequis : unsupported*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/inventaires" \
  -H "X-Bridge-Key: <clé API>"
```

## Lettrages

### `GET /api/lettrages`

Écritures non lettrées (SQL du pont, pas d'OM lettrage)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `tiers` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/lettrages" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/lettrages`

Lettrage transactionnel sur le serveur Sage

*Catégorie : Écriture · Prérequis : sql*

Corps de la requête (obligatoire) — `LettrageRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `tiers` | string | non | oui | — |
| `ecNos` | liste de integer (int32) | non | oui | — |

```json
{
  "tiers": "string",
  "ecNos": [
    0
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/lettrages" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "tiers": "string",
  "ecNos": [
    0
  ]
}'
```

### `DELETE /api/lettrages`

Délettrage sur le serveur Sage

*Catégorie : Écriture · Prérequis : sql*

Corps de la requête (obligatoire) — `DelettrageRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `tiers` | string | non | oui | — |
| `code` | string | non | oui | — |

```json
{
  "tiers": "string",
  "code": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/lettrages" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "tiers": "string",
  "code": "string"
}'
```

## Rapprochements

### `GET /api/rapprochements`

Écritures de trésorerie et colonne de pointage

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/rapprochements" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/rapprochements`

Pointer / dépointer EC_Point

*Catégorie : Écriture · Prérequis : sql*

Corps de la requête (obligatoire) — `PointerRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `ecNos` | liste de integer (int32) | non | oui | — |
| `pointe` | boolean | non | oui | — |

```json
{
  "ecNos": [
    0
  ],
  "pointe": false
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/rapprochements" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "ecNos": [
    0
  ],
  "pointe": false
}'
```

## Règlements

### `GET /api/reglements`

Liste des règlements ou échéances ouvertes

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `tiers` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/reglements" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/reglements`

Créer un règlement (sans imputation d'échéance)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `CreateReglementRequest` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `tiersNumero` | string | non | oui | — |
| `tiersType` | string | non | oui | — |
| `montant` | number (double) | non | non | — |
| `journal` | string | non | oui | — |
| `date` | string (date-time) | non | oui | — |
| `mode` | string | non | oui | — |
| `compteGeneral` | string | non | oui | — |
| `reference` | string | non | oui | — |
| `libelle` | string | non | oui | — |
| `piece` | string | non | oui | — |

```json
{
  "tiersNumero": "string",
  "tiersType": "string",
  "montant": 0.0,
  "journal": "string",
  "date": "2026-01-31T00:00:00",
  "mode": "string",
  "compteGeneral": "string",
  "reference": "string",
  "libelle": "string",
  "piece": "string"
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/reglements" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "tiersNumero": "string",
  "tiersType": "string",
  "montant": 0.0,
  "journal": "string",
  "date": "2026-01-31T00:00:00",
  "mode": "string",
  "compteGeneral": "string",
  "reference": "string",
  "libelle": "string",
  "piece": "string"
}'
```

## SQL

### `GET /api/sql/info`

Infos détaillées de la base SQL (optionnel, si SqlRead connecté)

*Catégorie : Lecture · Prérequis : sql*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/sql/info" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/sql/tables`

Liste des tables SQL

*Catégorie : Lecture · Prérequis : sql*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/sql/tables" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/sql/tables/{table}/columns`

Colonnes d'une table

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `table` | path | string | oui | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/sql/tables/<table>/columns" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/sql/tables/{table}/entry`

Ligne par clé (?keyColumn=&keyValue=)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `table` | path | string | oui | — |
| `keyColumn` | query | string | non | — |
| `keyValue` | query | string | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/sql/tables/<table>/entry" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/sql/tables/{table}/rows`

Lignes paginées (?limit=&offset=)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `table` | path | string | oui | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/sql/tables/<table>/rows" \
  -H "X-Bridge-Key: <clé API>"
```

## Tarifs

### `GET /api/tarifs/articles`

Articles avec tarifs par catégorie (pagination, search)

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `search` | query | string | non | — |
| `limit` | query | integer (int32) | non | — |
| `offset` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/tarifs/articles" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/tarifs/categories`

Catégories tarifaires nommées (P_CATTARIF)

*Catégorie : Lecture · Prérequis : sql*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/tarifs/categories" \
  -H "X-Bridge-Key: <clé API>"
```

## Taxes

### `GET /api/taxes`

Codes taxe (F_TAXE) lus par le pont

*Catégorie : Lecture · Prérequis : sql*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `sens` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/taxes" \
  -H "X-Bridge-Key: <clé API>"
```

## Transformations

### `POST /api/transformations`

Transformation générique vente/achat (devis→commande→BL→facture)

*Catégorie : Écriture · Prérequis : om*

Corps de la requête (obligatoire) — `TransformDocumentRequestWrapper` :

| Champ | Type | Obligatoire | Nullable | Description |
|---|---|---|---|---|
| `sourceType` | string | non | oui | — |
| `sourceId` | string | non | oui | — |
| `targetType` | string | non | oui | — |
| `domaine` | string | non | oui | — |
| `mode` | string | non | oui | — |
| `docType` | string | non | oui | — |
| `piece` | string | non | oui | — |
| `targetDocType` | string | non | oui | — |
| `lignes` | liste de TransformLineSelection | non | oui | — |
| `lignes[].numero` | integer (int32) | non | non | — |
| `lignes[].quantite` | number (double) | non | oui | — |

```json
{
  "sourceType": "string",
  "sourceId": "string",
  "targetType": "string",
  "domaine": "string",
  "mode": "string",
  "docType": "string",
  "piece": "string",
  "targetDocType": "string",
  "lignes": [
    {
      "numero": 0,
      "quantite": 0.0
    }
  ]
}
```

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/transformations" \
  -H "X-Bridge-Key: <clé API>" \
  -H "Content-Type: application/json" \
  -d '{
  "sourceType": "string",
  "sourceId": "string",
  "targetType": "string",
  "domaine": "string",
  "mode": "string",
  "docType": "string",
  "piece": "string",
  "targetDocType": "string",
  "lignes": [
    {
      "numero": 0,
      "quantite": 0.0
    }
  ]
}'
```

## Système

### `GET /`

Accueil API

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — OK

```bash
curl -X GET "http://127.0.0.1:5080/" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/capabilities`

Capacités OM + tables SQL si SqlRead prêt

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/capabilities" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/om/diagnostics`

Diagnostic COM (bitness, ProgID détectés/recommandés)

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/om/diagnostics" \
  -H "X-Bridge-Key: <clé API>"
```

### `POST /api/om/reconnect`

Description non fournie par le service

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X POST "http://127.0.0.1:5080/api/om/reconnect" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/requests`

Journal des requêtes HTTP (corps + status)

*Catégorie : Système · Prérequis : aucun prérequis*

| Paramètre | Où | Type | Obligatoire | Description |
|---|---|---|---|---|
| `limit` | query | integer (int32) | non | — |
| `method` | query | string | non | — |
| `minStatus` | query | integer (int32) | non | — |
| `maxStatus` | query | integer (int32) | non | — |

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/requests" \
  -H "X-Bridge-Key: <clé API>"
```

### `DELETE /api/requests`

Vider le journal des requêtes

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X DELETE "http://127.0.0.1:5080/api/requests" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/routes`

Liste des routes et disponibilité

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/routes" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /api/writes`

Catalogue des écritures OM

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/api/writes" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /health`

État Sage + SQL + écritures

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — OK

```bash
curl -X GET "http://127.0.0.1:5080/health" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /ping`

Ping léger

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — OK

```bash
curl -X GET "http://127.0.0.1:5080/ping" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /swagger`

Documentation Swagger UI (OpenAPI)

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/swagger" \
  -H "X-Bridge-Key: <clé API>"
```

### `GET /swagger/v1/swagger.json`

Spécification OpenAPI JSON

*Catégorie : Système · Prérequis : aucun prérequis*

Réponses :

- **200** — Succès (JSON)
- **400** — Requête invalide / erreur métier Sage
- **401** — X-Bridge-Key manquant ou invalide
- **404** — Ressource introuvable
- **501** — Non supporté par les Objets Métiers
- **503** — OM ou SQL indisponible

```bash
curl -X GET "http://127.0.0.1:5080/swagger/v1/swagger.json" \
  -H "X-Bridge-Key: <clé API>"
```
