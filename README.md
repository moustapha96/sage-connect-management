# Sage-C Manager — versions publiées

Dépôt des **versions** de Sage-C Manager (HCT) : l'application de configuration et de supervision du connecteur Sage-C
(API REST pour Sage 100 via les Objets Métiers).

## Télécharger

Dernière version : onglet **[Releases](../../releases/latest)** → `SageC-Manager-Setup-<version>.exe`.

- Windows 10 version 1607 / Windows Server 2016 ou plus récent (64 bits).
- Chaque fichier est accompagné de sa signature (`.sig`) : l'application **refuse** d'installer une mise à jour dont la signature
  ne correspond pas. Les empreintes SHA-256 sont dans `SHA256SUMS.txt`.
- Sage-C Manager détecte les nouvelles versions et les installe pour vous (écran **Mises à jour**).

## Licence

Chaque installation a un **code unique** (écran *Licence* → « Code d'installation »). Communiquez-le à l'éditeur : vous recevez en
retour un **code de licence à 8 chiffres** lié à cette installation, à saisir dans l'écran *Licence*. La licence est vérifiée par
signature, date d'expiration et liste de révocation (`licenses/`). Sans licence valide, l'application reste en mode supervision
(lecture seule).

## Documentation de l'API

Tous les endpoints du service sont documentés :

- [`docs/API.md`](docs/API.md) — référence complète (paramètres, exemples de corps, commandes curl) ;
- [`docs/openapi.json`](docs/openapi.json) — spécification OpenAPI 3 ;
- [`docs/postman_collection.json`](docs/postman_collection.json) — collection Postman (variables `baseUrl` et `apiKey`).

Elle est aussi disponible dans l'application (écran **API & documentation**) et, si le service la publie, sur `/swagger`.

## Dossier `licenses/`

Fichiers générés par l'éditeur : enregistrements de licence signés et liste de révocation signée. Ils ne contiennent aucune donnée
personnelle (un alias remplace le nom du client) et sont inutilisables sur une autre installation.
