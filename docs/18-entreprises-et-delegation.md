# 18 — Entreprises, niveaux de délégation et fonctions activables

> **Statut : conception, implémentée en partie.** Le registre, le claim `company`, le cloisonnement des données et le contrôle des fonctions (`FeatureGate`) sont en place ; le reste est listé en section 11. Ce document prolonge les documents 13 (authentification), 14 (comptes et console) et 15 (droits). Les points à trancher sont listés en section 9.

## 1. Constat et objectifs

Une même plateforme doit pouvoir servir **plusieurs entreprises** sans qu'elles se voient entre elles, avec des besoins très différents : certaines veulent tout déléguer, d'autres gardent leur annuaire et leur authentification, d'autres installent l'ensemble chez elles.

Objectifs :

1. Introduire l'**entreprise** comme périmètre d'isolation de toutes les données et de toutes les décisions.
2. Offrir **trois niveaux de délégation** (section 3), sur la même base de code.
3. Permettre d'**activer ou désactiver des fonctions entreprise par entreprise** (section 4). Exemple : une entreprise qui ne gère que des **produits et des profils**, sans comptes techniques ni identités.
4. Ne rien changer pour un déploiement existant : il devient une entreprise unique (section 8).

## 2. L'entreprise

| Attribut | Rôle |
|---|---|
| `id` | Identifiant technique (`[a-z0-9][a-z0-9-]{1,39}`), **immuable**. Il apparaît dans le jeton, les événements et les noms de topics. |
| `name` | Nom d'affichage |
| `level` | Niveau de délégation : `1`, `2` ou `3` (section 3) |
| `status` | `PROVISIONING`, `ACTIVE`, `SUSPENDED` (lecture seule, aucun ordre émis), `ARCHIVED` |
| `features` | Ensemble des fonctions activées (section 4) |
| `directories` | Annuaires cibles de l'entreprise (reprend `arc.directories.targets`, document 14) |
| `accountTypes`, `contractTypes` | Types de comptes et de contrats propres à l'entreprise (reprennent la configuration actuelle, document 14 § 2) |
| `authentication` | Source d'authentification : annuaire d'ARC (niveau 1) ou émetteur de jetons de l'entreprise (niveaux 2 et 3), voir section 3 |

Les types de comptes, de contrats et le catalogue d'annuaires sont aujourd'hui portés par la **configuration du déploiement**. Ils deviennent des **valeurs par entreprise**, la configuration du déploiement servant de modèle par défaut à la création d'une entreprise.

## 3. Trois niveaux de délégation

| | **Niveau 1 : délégation complète** | **Niveau 2 : délégation de la gouvernance** | **Niveau 3 : autonomie** |
|---|---|---|---|
| Plateforme (services, base, bus) | Hébergée par l'opérateur | Hébergée par l'opérateur | Installée par l'entreprise |
| Annuaire(s) des comptes | **Annuaire de l'opérateur** : les comptes de l'entreprise y sont créés | Annuaires de l'entreprise | Annuaires de l'entreprise |
| Authentification des utilisateurs d'ARC | `arc-auth` de l'opérateur, contre l'annuaire de l'opérateur | **`arc-auth` de l'entreprise**, contre ses annuaires ; la plateforme fait confiance à son émetteur de jetons | `arc-auth` de l'entreprise |
| Agents de collecte et de provisioning | Côté opérateur | **Chez l'entreprise**, connexion sortante vers le bus | Chez l'entreprise |
| Entreprises sur la plateforme | Plusieurs | Plusieurs | Une, ou plusieurs filiales |
| Isolation | Logique (identifiant d'entreprise partout) | Logique, et physique pour l'authentification et les agents | Totale |

```mermaid
flowchart LR
    subgraph OP["Plateforme de l'opérateur"]
        PM[product-manager]
        IM[identity-manager]
        PUB[arc-publisher]
        REG[Registre des entreprises]
    end
    subgraph N1["Niveau 1"]
        AUTH1[arc-auth opérateur] --> DIR1[(Annuaire opérateur<br/>une branche par entreprise)]
    end
    subgraph N2["Niveau 2 : chez l'entreprise"]
        AUTH2[arc-auth entreprise] --> DIR2[(Annuaires entreprise)]
        AG2[Agents] --> DIR2
    end
    subgraph N3["Niveau 3 : tout chez l'entreprise"]
        ALL[Plateforme complète]
    end
    AUTH1 -- "jeton (claim company)" --> OP
    AUTH2 -- "jeton signé par l'entreprise" --> OP
    AG2 -- "événements et ordres (ACL par entreprise)" --> OP
    PUB --> DIR1
    REG --- PM
    REG --- IM
```

### Niveau 1 : délégation complète

> **Correspondance avec les modèles proposés** : niveau 1 = **full SaaS**, niveau 2 = **hybride**, niveau 3 = **full on-premise**. Les schémas de chaque modèle, la répartition de l'exploitation, la place des mots de passe dans les agents et le module d'audit sont au document 20.

- Les utilisateurs de l'entreprise n'existent que dans l'annuaire de l'opérateur, **dans une branche dédiée** (`ou=<entreprise>`), avec une administration déléguée limitée à cette branche.
- `arc-publisher` provisionne dans cet annuaire ; les types de comptes de l'entreprise désignent des branches de **sa** branche uniquement.
- Les groupes qui donnent les rôles d'ARC (`arc-admins`, `arc-publishers`, `arc-readers`, document 13 § 4) existent par entreprise, dans sa branche.
- L'identifiant de connexion est qualifié par l'entreprise (`<entreprise>/<identifiant>` ou un sous-domaine de console) ; l'entreprise est déduite de l'URL ou du préfixe, jamais d'un champ libre modifiable après authentification.

### Niveau 2 : délégation de la gouvernance

- L'entreprise garde ses annuaires et son authentification. Pour que la plateforme n'ait **jamais besoin de joindre l'annuaire de l'entreprise**, l'entreprise exécute sa propre instance d'`arc-auth` : elle authentifie contre son annuaire et signe des jetons avec **sa clé**.
- La plateforme déclare dans le registre, par entreprise : l'émetteur (`iss`) et l'URL de son JWKS. Les services acceptent plusieurs émetteurs (résolution de l'émetteur par `iss`, puis validation avec les clés de cet émetteur) et **rejettent** un jeton dont le claim `company` ne correspond pas à l'émetteur déclaré.
- Les agents tournent chez l'entreprise et se connectent au bus de la plateforme avec des identifiants propres à l'entreprise (section 6). Un bus local chez l'entreprise, relié par un pont, est une variante à l'étude (document 20, § 4).
- Les règles de mots de passe et le stockage des secrets de l'annuaire sont configurés dans les agents et restent dans le réseau de l'entreprise (document 20, § 5).

### Niveau 3 : autonomie

- Tout est installé chez l'entreprise, avec les charts Helm et la documentation. Un seul émetteur, un seul registre ; l'entreprise peut déclarer plusieurs entreprises (filiales) si elle le souhaite.
- Les fonctions activables (section 4) restent disponibles : l'entreprise peut en désactiver.

## 4. Fonctions activables par entreprise

Le registre porte, pour chaque entreprise, la liste des **fonctions** actives. Une fonction est un ensemble cohérent d'API, d'écrans et de traitements.

| Clé | Fonction | Dépend de |
|---|---|---|
| `products` | Produits et profils (entitlements, périmètres TIER0 à TIER2) | n/a |
| `accounts.service` | Comptes non utilisateurs (comptes techniques) | `products` |
| `identities` | Identités humaines | n/a |
| `accounts.user` | Comptes utilisateurs | `identities` |
| `contracts` | Contrats des identités | `identities` |
| `teams` | Équipes, responsables, membres | `identities` |
| `roles-activities` | Rôles, activités, assignations | `identities`, `products`, `accounts.user` |
| `discovery` | Découverte des comptes à partir de l'annuaire collecté | `accounts.service` ou `accounts.user` |
| `siem-feed` | Publication des événements vers un SIEM (documents 05 et 06) | n/a |
| `rights-requests` | Demandes de droits par les collaborateurs (document 15, § 5.4, à venir) | `teams`, `roles-activities` |

Règles :

- Activer une fonction **active ses dépendances** ; en désactiver une qui est requise par une autre fonction active est refusé.
- **Exemple « produits et profils seulement »** : `features = [products]`. Les routes `/accounts` (comptes techniques), `/identities`, `/teams`, `/roles`, `/activities` répondent `403` avec le code `FEATURE_DISABLED` ; la console masque les menus correspondants ; aucun traitement de découverte n'est exécuté.
- **Désactiver n'efface rien** : les données déjà créées sont conservées mais inaccessibles ; les ordres déjà émis suivent leur cours. Réactiver rend l'ensemble.
- Les **valeurs par défaut** à la création d'une entreprise sont définies par niveau et par offre commerciale, dans le registre (modèles de fonctions), pas dans le code.
- Les décisions de fonction sont **prises côté serveur** par chaque service (un composant commun `FeatureGate` placé devant les contrôleurs). La console ne fait que refléter l'état (`GET /companies/me`).

## 5. Impacts par composant

| Composant | Changement |
|---|---|
| **Registre des entreprises** (nouveau) | Source de vérité des entreprises, de leurs fonctions, annuaires, types et émetteurs de jetons. Les autres services le lisent (cache court, invalidation par un événement `arc.sync.company`). |
| `arc-auth` | Ajoute le claim `company` au jeton ; applique les groupes de rôles de l'entreprise ; limiteur de tentatives par entreprise et identifiant. Nouveau rôle `ARC_OPERATOR` (section 6). |
| `product-manager`, `identity-manager` | Colonne `company` sur **toutes** les tables, incluse dans les clés uniques ; filtre systématique par l'entreprise du jeton (discriminant Hibernate `@TenantId`) ; migrations Flyway ; `FeatureGate`. Matricules : séquence par entreprise (section 9). |
| `arc-publisher` | L'ordre porte `company` ; l'annuaire cible et le routage viennent de l'entreprise ; l'ordre est publié sur le topic des ordres de l'entreprise. |
| `arc-consolidator` | `company` obligatoire sur chaque événement, **déduite du topic** (jamais de la charge utile) ; clé de partition préfixée par l'entreprise. Un agent conforme qui publie directement sur `arc.sync.*` applique la même règle. |
| Agents (`arc-agent-ad`, `arc-agent-openldap`) | Paramètre `COMPANY` ; un agent ignore les ordres d'une autre entreprise ou d'un autre annuaire. |
| `arc-console` | Affiche l'entreprise courante ; menus déduits des fonctions actives ; écran **Entreprises** réservé à `ARC_OPERATOR`. |
| Bus de messages | Attribut `company` (extension CloudEvents) obligatoire ; topics et droits d'accès par entreprise (section 6). |
| Déploiement | Mode **mono-entreprise** par défaut (`ARC_COMPANIES_ENABLED=false`), identique au comportement actuel. |

## 6. Isolation et sécurité

- **L'entreprise vient du jeton, jamais de la requête.** Aucun corps, paramètre ou en-tête ne peut la désigner ; le filtre de persistance la lit dans le contexte de sécurité.
- **Défense en profondeur** : en plus du filtre applicatif, des politiques *row level security* PostgreSQL par entreprise (variable de session positionnée à chaque transaction) rendent une fuite entre entreprises impossible même en cas d'oubli dans une requête.
- **Messagerie** : topics `iam.raw.<entreprise>.<source>` et `arc.orders.<entreprise>` pour les agents. Chaque entreprise de niveau 2 reçoit des identifiants Kafka dont les **ACL** n'autorisent que ses propres topics. Un routeur de la plateforme les rattache aux flux communs avec l'attribut `company`.
- **Rôle opérateur** : `ARC_OPERATOR` administre les entreprises (création, fonctions, suspension) **sans accès aux données d'une entreprise**. Un accès de support aux données exige un jeton dédié, limité dans le temps et journalisé.
- **Secrets par entreprise** : clés de signature (niveaux 2 et 3), identifiants Kafka, comptes de service des annuaires. Aucun secret n'est partagé entre entreprises.
- **Tests de non-régression d'isolation** : chaque API testée avec deux entreprises (lecture, écriture, identifiants devinés) et avec un jeton émis pour l'autre.
- **Sortie d'une entreprise** : passage en `ARCHIVED`, export, puis purge des données (base, topics, annuaire de niveau 1) sur demande, avec trace.

## 7. Intégrer une entreprise

**Niveau 1**

1. Créer l'entreprise dans le registre (niveau 1, fonctions du modèle choisi).
2. Créer sa branche d'annuaire et ses groupes de rôles ; désigner le premier administrateur.
3. Configurer ses types de comptes et ses périmètres ; vérifier un ordre de bout en bout.
4. Passer en `ACTIVE`.

**Niveau 2**

1. Créer l'entreprise (niveau 2) et déclarer l'émetteur de jetons et son JWKS.
2. Livrer à l'entreprise : le chart `arc-auth`, les agents, les identifiants du bus (ACL).
3. L'entreprise installe, branche ses annuaires et vérifie la remontée des événements.
4. Contrôler la chaîne complète (jeton, droits, ordre, exécution par l'agent), puis passer en `ACTIVE`.

**Niveau 3**

1. Fournir les versions, les charts et la documentation d'exploitation.
2. L'entreprise installe et configure son registre (mono-entreprise par défaut).

## 8. Migration d'un déploiement existant

- Une migration Flyway par service ajoute la colonne `company` avec la valeur `default` sur les données existantes ; les clés uniques sont reconstruites avec `company`.
- Le registre est créé avec l'entreprise `default` (niveau 3, toutes fonctions actives).
- Avec `ARC_COMPANIES_ENABLED=false`, le jeton n'a pas besoin de claim `company` : la valeur `default` est utilisée. Rien ne change pour l'exploitant.
- Les messages déjà en vol sans `company` sont lus comme `default`.

## 9. Points à trancher

| Sujet | Options | Recommandation |
|---|---|---|
| Où vit le registre | Nouveau service ; module d'`identity-manager` | **Retenu** : nouveau service `arc-companies`, car `product-manager` et `identity-manager` en dépendent à égalité |
| Annuaire du niveau 1 | Une branche par entreprise dans un annuaire ; un annuaire par entreprise | Une branche par entreprise, plus simple ; un annuaire dédié si une entreprise l'exige |
| Unicité des identifiants (niveau 1) | Séquence globale ; préfixe par entreprise | Séquence globale pour les matricules, afin d'éviter toute collision dans l'annuaire commun |
| Matricules (niveaux 2 et 3) | Séquence par entreprise ; globale | Par entreprise |
| Fonctions : portage dans le jeton | Claim `features` ; lecture du registre | Lecture du registre avec cache court (un jeton valide ne doit pas conserver une fonction retirée) |
| Topics par entreprise | Topics dédiés ; topics partagés avec attribut | Dédiés à la périphérie (agents), partagés au centre |
| Authentification du niveau 2 | `arc-auth` chez l'entreprise ; relais vers son annuaire via l'agent | `arc-auth` chez l'entreprise : aucun accès entrant aux annuaires |
| Séparation de la console | Une URL par entreprise ; une URL commune avec sélection | Une URL par entreprise (sous-domaine) |

## 10. Plan de mise en œuvre

1. **Fondations** : registre, claim `company`, colonne `company` et filtre sur `product-manager` et `identity-manager`, événements et ordres qualifiés, tests d'isolation.
2. **Fonctions** : `FeatureGate`, catalogue de fonctions, menus de la console, écran **Entreprises**.
3. **Niveau 2** : résolution multi-émetteurs, ACL par entreprise, livraison d'`arc-auth` et des agents côté entreprise.
4. **Niveau 1** : provisioning automatisé de la branche d'annuaire et des groupes de rôles, administration déléguée.

## 11. État d'implémentation

### Réalisé

| Élément | Réalisation |
|---|---|
| Registre | Service `arc-companies` : entreprises, niveau, statut, fonctions activées. `GET /companies/me` (tout appelant authentifié) ; administration réservée à `ARC_OPERATOR`, avec journal d'audit. Entreprise `default` créée par la migration initiale (niveau 3, `ACTIVE`, toutes fonctions). |
| Fonctions | Catalogue de 10 fonctions avec dépendances (section 4). Création : l'ensemble est complété de ses dépendances. Désactiver une fonction requise : refus (409). `ARCHIVED` est final. Désactiver n'efface aucune donnée. |
| Jeton | `POST /token` accepte `company` ; le claim `company` est signé dans le jeton. Sans valeur : `default`. Rôle `ARC_OPERATOR` attribué par `ARC_AUTH_ROLE_OPERATOR_GROUP` (désactivé si vide). |
| Cloisonnement | `identity-manager` et `product-manager` : colonne `company` sur toutes les tables, clés uniques incluses, filtre Hibernate `@TenantId` alimenté par le jeton (migrations Flyway V9 et V8). Aucun corps ni paramètre ne peut désigner l'entreprise. |
| `FeatureGate` | Annotation `@RequiresFeature` et intercepteur dans `identity-manager` et `product-manager` : `403 FEATURE_DISABLED` si la fonction est désactivée, `503 FEATURES_UNAVAILABLE` si le registre est injoignable sans valeur en cache (refus par défaut). |
| Quotas | Rattachés à la fonction `products`. |

### Configuration côté services

| Propriété | Rôle |
|---|---|
| `arc.companies.registry-url` | URL du registre. Absente : fonctions lues dans la configuration locale (mode mono-entreprise). |
| `arc.companies.cache-ttl` | Durée du cache des fonctions (`PT1M` par défaut). Une valeur périmée est conservée si le registre ne répond pas, avec nouvelle tentative après 10 s. |
| `arc.features.disabled` | Liste de fonctions désactivées en configuration locale. |

### Reste à faire

- Qualification par `company` des ordres et événements (`arc-publisher`, `arc-consolidator`, agents), topics et ACL par entreprise.
- Console : menus déduits de `GET /companies/me`, écran **Entreprises**.
- Niveau 1 : provisioning de la branche d'annuaire et des groupes de rôles.
- Niveau 2 : résolution multi-émetteurs, livraison d'`arc-auth` et des agents côté entreprise.
- Matricules : séquence par entreprise.
- Jeton de service pour le contrôle des fonctions hors requête HTTP.
- Modèles de fonctions par niveau et par offre.
- Événement `arc.sync.company` pour invalider les caches.
- *Row level security* PostgreSQL.
- Lecture seule effective pour le statut `SUSPENDED`.
- Module d'audit (historique des files dans Kibana) : document 20, § 6.