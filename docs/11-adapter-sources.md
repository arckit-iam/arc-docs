# 11 — Agents et connecteurs

## 1. La notion d'agent

Un **agent** est le **connecteur** d'un système : annuaire, application métier, système RH, achats, gestion des contrats. Il est le seul composant de la plateforme qui connaît ce système. Il fait deux choses :

| Sens | Ce que fait l'agent | Interface Kafka |
|---|---|---|
| **Remontée** | Observe les changements du système, les **traduit lui-même** dans le modèle commun ARC et les publie. | `arc.sync.identity`, `arc.sync.entitlement`, `arc.sync.assignment`, et les référentiels `arc.ref.*` (section 5) |
| **Exécution** | Lit les ordres adressés à son système, ignore les autres, les exécute dans le système. | `arc.provisioning.identity`, `arc.provisioning.entitlement`, `arc.provisioning.assignment` |

Il n'y a **aucune étape intermédiaire** entre l'agent et le bus : pas de consolidateur, pas de normalisation centrale. Chaque agent produit directement le contrat public de la plateforme. Un agent peut ne faire qu'un des deux sens (un système en lecture seule n'a pas d'exécution ; un système qu'on ne fait qu'alimenter n'a pas de remontée).

```mermaid
flowchart LR
    AD["Active Directory"] <--> AGAD["arc-agent-ad"]
    LDAP["OpenLDAP / Apache DS"] <--> AGLD["arc-agent-openldap"]
    RH["Système RH"] --> AGRH["agent RH"]
    ACH["Achats"] --> AGAC["agent achats"]
    CTR["Contrats"] --> AGCT["agent contrats"]
    APP["Application métier"] <--> AGAP["agent applicatif"]

    AGAD --> BUS[["Bus Kafka<br/>arc.sync.* / arc.ref.*"]]
    AGLD --> BUS
    AGRH --> BUS
    AGAC --> BUS
    AGCT --> BUS
    AGAP --> BUS

    PUB["arc-publisher"] --> ORD[["arc.provisioning.*"]]
    ORD --> AGAD
    ORD --> AGLD
    ORD --> AGAP

    BUS --> SVC["Services métiers<br/>(identity-manager, product-manager, …)"]
    SVC --> LOC[("Référentiels locaux")]
```

L'agent est déployé **près de son système**, avec ses propres secrets et ses propres règles. Il ne reçoit jamais de mot de passe ni de condensat de la plateforme ; il se connecte en sortie vers le bus. Un déploiement typique lance une instance par système cible (`ad://AD01`, `ldap://LDAP01`, `hr://SIRH01`...).

### 1.1 Qui lit quoi

La plateforme sépare nettement les rôles :

- **Les agents** écrivent les faits sur le bus : ce qui a changé dans leur système.
- **Les services métiers** (`identity-manager`, `product-manager`, et demain les services de contrats, d'achats...) **lisent** ces topics et mettent à jour leur **référentiel local**. C'est déjà le cas des comptes : `identity-manager` découvre les comptes à partir de `arc.sync.identity`.
- **Le bus** garde l'historique des faits ; l'état courant de chaque service est une projection reconstructible.

Aucun service n'interroge directement un système source : il passe par l'agent et par le bus.

## 2. Les modèles compatibles

Un agent est conforme s'il respecte l'interface Kafka d'un des modèles suivants. Le détail des champs est dans [00-modele-abstrait.md](00-modele-abstrait.md) ; un exemple complet de contrat figure dans [12-agent-openldap.md](12-agent-openldap.md), section 4.5.

| Modèle | Topics | Contenu | Statut |
|---|---|---|---|
| **Identité** | `arc.sync.identity` | Qui peut agir : personne, compte, compte de service | Disponible |
| **Droit** | `arc.sync.entitlement` | Ce qui donne accès : groupe, profil, rôle | Disponible |
| **Affectation** | `arc.sync.assignment` | Lien identité ↔ droit, avec périmètre éventuel | Disponible |
| **Référentiel** | `arc.ref.<domaine>` | Valeurs de référence d'un domaine : types de contrat, catégories d'achat, codes organisationnels | Format retenu, non implémenté (section 5) |

Règles communes à tous les agents :

- Message JSON UTF-8 ; un événement par message ; horodatage ISO 8601 avec fuseau.
- `system` identifie le système source sous la forme `schéma://nom` (`ad://AD01`, `ldap://LDAP01`, `hr://SIRH01`).
- `id` de l'événement **déterministe** (même changement, même identifiant) : un rejeu est sans effet pour un consommateur idempotent.
- Clé de message stable pour un même objet : les événements d'un objet restent ordonnés dans une partition.
- Publication acquittée (`acks=all`) **avant** d'avancer le curseur de reprise ; livraison au moins une fois.
- Aucun secret dans les événements (ni mot de passe, ni condensat, ni jeton).
- En multi-entreprises, l'entreprise est déduite du topic, jamais de la charge utile (voir [18-entreprises-et-delegation.md](18-entreprises-et-delegation.md)).
- Un champ inconnu est ignoré par les consommateurs : on ajoute des champs sans casser le contrat.

## 3. Les agents livrés

| Agent | Remontée | Exécution | Notes |
|---|---|---|---|
| `arc-agent-ad` | Événements Windows relayés par WEF, traduits et publiés sur `arc.sync.*` (depuis la version 0.3.0) | Création, modification, suppression de comptes et groupes, affectations | La collecte est activée par `ARC_AGENT_COLLECTION_ENABLED`, sur une seule instance par flux WEF (annexe A) |
| `arc-agent-openldap` | Recherche persistante ou Syncrepl, curseur de reprise | Idem, sur OpenLDAP et Apache DS | Voir [12-agent-openldap.md](12-agent-openldap.md) |

`arc-consolidator`, qui traduisait auparavant les événements bruts, est **déprécié** : chaque agent fait désormais cette traduction lui-même.

## 4. Écrire ou adapter un agent

Un agent est **personnalisable et remplaçable**. Le client peut adapter, dupliquer ou remplacer un agent tant qu'il respecte l'interface Kafka de la section 2. La plateforme ne change pas.

Pour un nouveau système :

1. Choisir le modèle (identité, droit, affectation, référentiel) pour chaque type d'objet du système.
2. Écrire la traduction du format natif vers le contrat : un mappeur par famille, testé sur des exemples réels.
3. Publier sur le bon topic avec la clé et l'identifiant décrits ci-dessus.
4. Si le système reçoit des ordres : lire `arc.provisioning.*`, filtrer sur son `system`, exécuter, être idempotent.
5. Conserver un curseur de reprise (topic compacté, ou fichier) et le faire avancer après acquittement Kafka.
6. Éviter l'écho : ne pas republier comme changement externe ce que l'agent vient d'écrire lui-même (champ `origin`).

Ce qui n'existe pas encore : un schéma versionné du contrat vérifié au niveau du bus, et une suite de tests de conformité que le client pourrait exécuter sur son agent. Le contrat est décrit par les documents 00 et 12 et par les agents de référence.

## 5. Agents de référentiels : RH, achats, contrats

Les agents ne servent pas qu'aux annuaires. Un agent RH, un agent achats ou un agent contrats publie des faits sur le bus, et ce sont les services métiers qui les lisent pour tenir leur référentiel local, de la même façon que pour les comptes.

Deux sortes de faits sont à distinguer :

- **Les faits sur des personnes ou des droits** restent dans les trois modèles existants. Une personne arrivée dans le SIRH est une identité (`arc.sync.identity`) ; son type de contrat ou son service sont des attributs de cette identité ; une fonction ou un périmètre qui donne accès est un droit et une affectation.
- **Les valeurs de référence** (la liste des types de contrat, les catégories d'achat, les codes de service avec leur durée de validité) n'appartiennent à aucune personne : elles forment un **catalogue**. Elles ont leur propre famille de topics, `arc.ref.<domaine>`.

### 5.1 Décision : une enveloppe générique, des attributs par domaine

Le choix était entre un topic générique unique et un schéma propre à chaque domaine. La décision est un **compromis** : une enveloppe commune à tous les domaines, un topic par domaine, et un jeu d'attributs que chaque domaine déclare.

```json
{
  "id": "hr_SIRH01_contract_CDI_20261205T101500.000Z",
  "timestamp": "2026-12-05T10:15:00+01:00",
  "eventType": "MODIFIED",
  "source": "hr",
  "system": "hr://SIRH01",
  "sourceEventId": 0,
  "domain": "contract",
  "code": "CDI",
  "label": "Contrat à durée indéterminée",
  "validFrom": "2026-01-01",
  "validTo": null,
  "attributes": [
    { "name": "durationMonths", "value": "0" },
    { "name": "trialPeriodMonths", "value": "3" }
  ],
  "origin": "external"
}
```

| Champ | Rôle |
|---|---|
| `domain` | Domaine du référentiel (`contract`, `purchase-category`, `org-unit`...), identique au suffixe du topic |
| `code` | Code stable de la valeur ; la clé de message est `<domaine>:<code>` (`contract:CDI`) |
| `label` | Libellé lisible |
| `validFrom`, `validTo` | Période de validité ; `validTo` absent tant que la valeur est en vigueur |
| `attributes` | Attributs propres au domaine (durée, plafond, famille...), sous forme de couples nom et valeur |
| `eventType` | `CREATED`, `MODIFIED`, `DELETED` (une valeur supprimée n'est plus proposée ; les faits passés restent valides) |

Pourquoi ce compromis :

- **Générique par l'enveloppe** : un service qui ne connaît pas un domaine peut quand même stocker, afficher et historiser ses valeurs ; ajouter un domaine n'exige aucun développement dans la plateforme.
- **Spécifique par les attributs** : chaque domaine publie la liste de ses attributs (nom, type, obligatoire ou non) dans sa description de contrat. Le service qui consomme valide ce qu'il utilise et ignore le reste.
- Un topic unique pour tous les domaines serait plus simple à créer, mais mélangerait des rythmes, des droits d'accès et des durées de rétention très différents. Un topic par domaine permet des droits Kafka précis (un service d'achats ne lit pas les référentiels RH).

Restent à fixer avant implémentation : la liste des domaines initiaux, la rétention des topics (compactés par clé pour garder la dernière valeur de chaque code), et la gestion du multi-entreprises. Le format est **retenu** mais **non implémenté** : aucun agent de référentiel n'est encore livré.

### 5.2 Ce que fait un service métier

Un service qui a besoin d'un référentiel :

1. s'abonne à `arc.ref.<domaine>` avec son propre groupe de consommateurs ;
2. à chaque événement, crée, met à jour ou retire la ligne correspondante dans sa table locale, clé `(entreprise, domaine, code)` ;
3. ignore un événement déjà traité (même `id`) ;
4. n'écrit jamais dans le système source : une valeur de référence se modifie dans le système qui en est propriétaire (par exemple le SIRH), l'agent la remonte.

Au démarrage ou après une panne, il relit le topic depuis le début : la projection se reconstruit.

## Annexe A. Transport des événements Active Directory

Les contrôleurs de domaine sont sur Windows : un collecteur lit les événements de sécurité par **WEF** (Windows Event Forwarding) et les dépose, au format JSON brut, sur le topic technique de l'agent AD, `iam.raw.activedirectory`. Ce topic **ne fait pas partie du contrat public** : seul `arc-agent-ad` le lit. L'agent traduit chaque événement et le publie sur `arc.sync.*`. La mise en place du collecteur est décrite dans [03-collecte-ad.md](03-collecte-ad.md).

```text
DC ──WEF──► WEC ──collecteur──► iam.raw.activedirectory ──► arc-agent-ad ──► arc.sync.identity | entitlement | assignment
```

Identifiants d'événement pris en charge :

| Famille | EventID Windows | Types ARC produits |
|---|---|---|
| Identité | 4720, 4722, 4725, 4726, 4738, 4781 | `CREATED`, `ENABLED`, `DISABLED`, `DELETED`, `MODIFIED`, `RENAMED` |
| Droit | 4727, 4754, 4731, 4730, 4734, 4758 | `CREATED`, `MODIFIED`, `DELETED` |
| Affectation | 4728, 4732, 4756, 4729, 4733, 4757 | `ADDED`, `REMOVED` |

Les autres événements sont ignorés ; un événement illisible est journalisé et ignoré. L'identifiant de l'événement ARC est `<ordinateur>_<EventRecordID>` : une relecture après redémarrage republie le même identifiant.

Exemple d'événement brut déposé par le collecteur (création de compte, 4720) :

```json
{
    "EventID": 4720,
    "TimeCreated": "2026-04-19 21:04:34 +0200",
    "EventRecordID": 4947125,
    "Channel": "Security",
    "Computer": "DC01.iap.local",
    "Message": "A user account was created. ...",
    "StringInserts": ["wef-test-1454", "IAP", "S-1-5-21-984562994-3965904818-3631805304-1197", "S-1-5-21-984562994-3965904818-3631805304-500", "administrator", "IAP", "0x69f92"]
}
```

Le même événement, après traduction par l'agent, sur `arc.sync.identity` :

```json
{
    "id": "DC01.iap.local_4947125",
    "timestamp": "2026-04-19T21:04:34+02:00",
    "eventType": "CREATED",
    "source": "activedirectory",
    "system": "DC01.iap.local",
    "sourceEventId": 4720,
    "name": "wef-test-1454",
    "displayName": "wef-test-1454",
    "externalId": "S-1-5-21-984562994-3965904818-3631805304-1197",
    "type": "user",
    "origin": null,
    "changedAttributes": []
}
```

### Exemple de configuration Fluent Bit (WEC)

```ini
[SERVICE]
    Flush        1
    Log_Level    info

[INPUT]
    Name          winevtlog
    Channels      Security
    Tag           arc
    event_query   <QueryList><Query Id="0"><Select Path="Security">*[System[(EventID=4720 or EventID=4722 or EventID=4725 or EventID=4726 or EventID=4727 or EventID=4728 or EventID=4729 or EventID=4730 or EventID=4731 or EventID=4732 or EventID=4733 or EventID=4734 or EventID=4738 or EventID=4754 or EventID=4756 or EventID=4757 or EventID=4758)]]</Select></Query></QueryList>

[OUTPUT]
    Name         kafka
    Match        arc
    Brokers      kafka.iap.local:30092
    Topics       iam.raw.activedirectory
    Format       json
    rdkafka.request.required.acks all
```

Pour d'autres systèmes en syslog (équipements, ISDS), le même principe s'applique : un collecteur dépose le format natif sur un topic technique, et un **agent dédié** le traduit en `arc.sync.*`. Aucun agent ISDS n'existe encore.
