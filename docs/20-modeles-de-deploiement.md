# 20 — Modèles de déploiement et architectures

Ce document montre, schémas à l'appui, **où tourne chaque composant** selon le modèle choisi. Il complète le document 18 (niveaux de délégation, fonctions activables) et ne traite pas des conditions commerciales.

## 1. Les trois modèles

| Modèle | Niveau (doc 18) | Qui porte quoi |
|---|---|---|
| **Full SaaS** | 1 | Arckit porte **tout** : plateforme, bus de messages, annuaire des comptes, authentification, agents, exploitation. Le client utilise la console. |
| **Hybride** | 2 | Arckit porte la plateforme et la console. Le client garde chez lui ses annuaires, son authentification et ses **agents** (déportés). Le bus de messages est hébergé par Arckit, ou relayé par un bus local chez le client (section 4). |
| **Full on-premise** | 3 | Le client installe et exploite **l'ensemble** chez lui. L'intégration (installation, configuration, branchement des sources) peut être accompagnée. |

Le **module d'audit** (section 6) est une option distincte, disponible en SaaS et en hybride.

### Légende des schémas

- Cadre **plein** : hébergé et exploité par Arckit.
- Cadre **en pointillé** : hébergé et exploité par le client.
- Les flèches indiquent le sens de la **connexion initiée** : en hybride, toutes les connexions entre le client et Arckit sont **sortantes depuis le client**. Aucun accès entrant vers les annuaires du client n'est nécessaire.

### Deux chemins pour les événements

Le contrat public de la plateforme est `arc.sync.*` (identités, droits, affectations). Tout ce qui est en aval ne lit que ces topics. Deux chemins y mènent :

1. **Agent conforme** : l'agent connaît son système, traduit lui-même ses changements dans le modèle commun et publie directement sur `arc.sync.*` (c'est le cas d'`arc-agent-openldap`). Aucun composant intermédiaire.
2. **Source brute** (Active Directory via WEF, ISDS via syslog) : le collecteur publie le format natif sur `iam.raw.*` et `arc-consolidator` le traduit en `arc.sync.*`.

Une spécificité client suit le premier chemin : le client écrit son agent et respecte le contrat (section 5), sans modifier la plateforme. Les schémas ci-dessous montrent le chemin direct ; `arc-consolidator` n'apparaît que lorsqu'une source brute est branchée.

## 2. Full SaaS

```mermaid
flowchart LR
    U["Utilisateurs du client"] --> CONSOLE
    subgraph ARC["Hébergé par Arckit"]
        direction LR
        CONSOLE["arc-console"] --> MGR["identity-manager<br/>product-manager"]
        MGR --- REG["arc-companies<br/>(registre)"]
        AUTH["arc-auth"] --- DIR[("Annuaire Arckit<br/>une branche par client")]
        MGR -- "ordres" --> BUS{{"Bus de messages"}}
        BUS --> PUB["arc-publisher"] --> DIR
        DIR -- "changements" --> AGT["Agents de collecte"] --> BUS
        BUS --> MGR
    end
```

Les comptes du client sont créés dans une branche dédiée de l'annuaire d'Arckit. Le client n'installe rien.

## 3. Full on-premise

```mermaid
flowchart LR
    subgraph CLIENT["Chez le client : tout est installé et exploité par le client"]
        direction LR
        CONSOLE["arc-console"] --> MGR["identity-manager<br/>product-manager"]
        MGR --- REG["arc-companies"]
        AUTH["arc-auth"] --- DIR[("Annuaires du client<br/>AD, OpenLDAP")]
        MGR -- "ordres" --> BUS{{"Bus de messages"}}
        BUS --> PUB["arc-publisher"] --> DIR
        DIR -- "changements" --> AGT["Agents de collecte"] --> BUS
        BUS --> MGR
    end
    INT["Accompagnement à l'intégration<br/>(facultatif)"] -. "installation, configuration" .-> CLIENT
```

Aucune donnée ne quitte le client. Le code et la documentation étant publics (EUPL-1.2), le client peut aussi installer seul ; l'intégration par Arckit est facultative.

## 4. Hybride

Deux variantes pour le bus de messages. La variante A est la référence ; la variante B répond à des contraintes précises (section 4.3).

### 4.1 Variante A : agents chez le client, bus chez Arckit

```mermaid
flowchart LR
    subgraph CLIENT["Chez le client"]
        direction TB
        AUTHC["arc-auth du client"] --- DIRC[("Annuaires du client")]
        AGT["Agents<br/>collecte et provisioning"] --- DIRC
    end
    subgraph ARC["Hébergé par Arckit"]
        direction TB
        BUS{{"Bus de messages<br/>ACL par client"}}
        CONSOLE["arc-console"] --> MGR["identity-manager<br/>product-manager"]
        MGR -- "ordres" --> BUS
        BUS --> MGR
        REG["arc-companies"] --- MGR
    end
    AGT -- "événements arc.sync.* (connexion sortante, TLS)" --> BUS
    AGT -- "lit les ordres du client (connexion sortante)" --> BUS
    AUTHC -- "jeton signé par le client (JWKS déclaré)" --> MGR
```

Pour une source brute (Active Directory, ISDS), `arc-consolidator` est exploité à côté du bus (chez Arckit ou chez le client) : il lit `iam.raw.*` et publie `arc.sync.*`.

### 4.2 Variante B : agents et bus local chez le client

```mermaid
flowchart LR
    subgraph CLIENT["Chez le client"]
        direction TB
        DIRC[("Annuaires du client")]
        AUTHC["arc-auth du client"] --- DIRC
        AGT["Agents"] --- DIRC
        BUSL{{"Bus local"}}
        AGT <--> BUSL
        PONT["Pont de réplication<br/>événements vers Arckit, ordres vers le client"]
        BUSL <--> PONT
    end
    subgraph ARC["Hébergé par Arckit"]
        direction TB
        BUS{{"Bus de messages"}}
        MGR["identity-manager<br/>product-manager<br/>arc-console"]
        MGR <--> BUS
    end
    PONT -- "connexion sortante, TLS" --> BUS
```

### 4.3 Choisir entre A et B

| Critère | Variante A | Variante B |
|---|---|---|
| Exploitation côté client | Agents seulement | Agents, bus local et pont |
| Coupure du lien avec Arckit | Les agents attendent ; les changements sont repris au retour (curseur de l'agent, document 12, § 4.8) | Le bus local tamponne ; reprise par le pont |
| Exploiter les événements en local (SIEM du client) | Via le module d'audit ou un consommateur autorisé sur le bus d'Arckit | Directement sur le bus local |
| Données sortant du réseau du client | Événements normalisés, sans mot de passe | Idem, et le client maîtrise le filtrage dans le pont |
| Statut | Conforme à la conception actuelle (document 18, § 6) | **À étudier** : pont, filtrage, contrat de réplication |

## 5. Mots de passe, politiques et agents (hybride)

**Principe de conception : l'agent est le seul composant qui touche aux secrets de l'annuaire.** Dans le modèle hybride, le client n'a donc pas à s'inquiéter de la sortie de ses règles de mots de passe ou de leur stockage :

- les **règles de mots de passe** (longueur, complexité, durée de vie, mot de passe initial et sa remise à l'utilisateur) et le **stockage** des secrets de l'annuaire sont configurés dans les **agents** ;
- ces informations **restent dans le réseau du client** : la plateforme ne transporte ni mot de passe, ni condensat ; les événements publiés n'en contiennent pas (document 12, § 4.5) ;
- la plateforme n'émet que des **ordres métier** (créer, activer, désactiver, ajouter à un groupe) ; l'agent décide comment les appliquer dans l'annuaire.

### Agents modifiables ou remplaçables

Un client peut **adapter, dupliquer (fork) ou remplacer** un agent, y compris par un développement interne, **tant que le contrat des ordres et de la synchronisation est respecté** :

| Élément du contrat | Où il est décrit |
|---|---|
| Événements de synchronisation (`arc.sync.identity`, `.entitlement`, `.assignment`) : structure, clés de message, identifiants déterministes, idempotence, absence de secret | Document 12, § 4.5 ; document 00 |
| Ordres de provisioning (`arc.provisioning.identity`, `.entitlement`, `.assignment`) : enregistrement `ProvisioningCommand`, idempotence, filtre par `targetSystem` | Document 12, § 3.1 |
| Reprise après coupure (curseur) | Document 12, § 4.8 |

Cette liberté est permise par la licence (document 19). Un agent modifié par le client est sous sa responsabilité ; le périmètre d'assistance est précisé à l'intégration.

### État actuel

La séparation est respectée (aucun secret dans les événements), mais **la politique de mots de passe configurable dans l'agent n'est pas encore livrée** : aujourd'hui, l'activation d'un compte AD exige un mot de passe conforme à la politique du domaine, non géré par les ordres (document 15). Elle est prévue, avec la publication du contrat d'agent versionné et d'un jeu de tests de conformité.

## 6. Module d'audit (historique dans Kibana)

### Rôle

Les files de messages contiennent l'historique des faits d'identité (document 02), mais avec une rétention limitée (par exemple 365 jours pour `iam.audit`, document 05). Le **module d'audit** est un service dédié qui **consomme les files d'une entreprise (`iam.*`, ordres) et les écrit dans Elasticsearch**, afin de les consulter et de les auditer dans **Kibana**, sur la durée, sans dépendre de la rétention du bus.

- Service **séparé** de la plateforme : il ne modifie rien, il lit.
- Une entreprise ne voit que ses propres événements (index et droits par entreprise).
- Optionnel : il s'ajoute à la plateforme et n'est pas requis à son fonctionnement.

### Deux façons de l'obtenir

```mermaid
flowchart LR
    subgraph SAAS["Audit hébergé par Arckit (SaaS ou hybride)"]
        direction LR
        BUS1{{"Bus de messages"}} --> AUD1["Module d'audit"] --> ES1[("Elasticsearch")] --> KIB1["Kibana<br/>hébergé par Arckit"]
    end
    subgraph LOCAL["Audit chez le client (hybride)"]
        direction LR
        BUS2{{"Bus de messages<br/>d'Arckit ou bus local"}} -- "connexion sortante" --> AUD2["Module d'audit<br/>installé chez le client"]
        AUD2 --> ES2[("Elasticsearch du client")] --> KIB2["Kibana du client"]
    end
```

| | Audit hébergé | Audit chez le client |
|---|---|---|
| Modèles | Full SaaS, hybride | Hybride |
| Qui exploite Elasticsearch et Kibana | Arckit | Le client |
| Où est conservé l'historique | Chez Arckit | Dans le réseau du client |

En on-premise, le client installe lui-même le module d'audit s'il le souhaite.

### Contraintes de conception

- Lecture seule sur le bus, avec un identifiant et des droits propres à l'entreprise (document 18, § 6).
- Écriture idempotente (l'identifiant d'événement sert de clé de document) ; reprise sans doublon.
- Aucun secret dans les documents indexés ; le contenu est celui des événements publiés.
- Durée de conservation et suppression à la sortie d'une entreprise : paramétrables.

> Kibana et Elasticsearch sont des marques de leurs propriétaires respectifs.

## 7. Qui exploite quoi

| Composant | Full SaaS | Hybride | Full on-premise |
|---|---|---|---|
| Console, `identity-manager`, `product-manager`, `arc-companies` | Arckit | Arckit | Client |
| `arc-publisher` | Arckit | Arckit | Client |
| `arc-consolidator` (sources brutes uniquement) | Arckit | Arckit ou client | Client |
| Bus de messages | Arckit | Arckit (A) ou client + Arckit (B) | Client |
| Annuaires des comptes | Arckit | **Client** | Client |
| `arc-auth` (authentification) | Arckit | **Client** | Client |
| Agents de collecte et de provisioning | Arckit | **Client** | Client |
| Mots de passe, règles, stockage des secrets | Arckit | **Client (dans ses agents)** | Client |
| Module d'audit (option) | Arckit | Arckit ou client | Client |

## 8. Points à trancher

| Sujet | Options | Recommandation |
|---|---|---|
| Bus en hybride | A (bus chez Arckit) ; B (bus local et pont) | A par défaut, B sur demande motivée, après étude du pont et du filtrage |
| Nom du module d'audit | À définir | Nom de dépôt provisoire `arc-audit` |
| Index Elasticsearch | Un index par entreprise ; un index partagé filtré | Un index par entreprise (isolation, suppression à la sortie) |
| Contrat d'agent | Documents seuls ; schémas versionnés et tests de conformité | Schémas versionnés et tests de conformité, avant d'encourager les agents tiers |
