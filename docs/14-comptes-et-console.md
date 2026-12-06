# 14 — Comptes, identités et console web (`product-manager`, `person-manager`, `arc-console`)

> **Statut : implémenté et validé en démonstration** (`demo/docker-compose.yml`). Ce document décrit la gestion des comptes rattachés aux produits et aux identités humaines, ainsi que la console web.

## 0. Vocabulaire : identité, personne, produit

- Une **identité** est ce qui possède des comptes et reçoit des droits. La notion est générique ; sa nature est **personne** ou **produit**.
- Une **personne** est identifiée par son **matricule**. Elle est gérée par `person-manager`. Le service ne distingue pas le collaborateur du prestataire : c'est son **contrat** (employé, prestataire, stagiaire...) qui porte le lien juridique.
- Un **produit** est une application ou un service. Il est géré par `product-manager` et possède des comptes applicatifs (`NON_USER`).
- Les topics `arc.sync.*` gardent leurs noms génériques : `arc.sync.identity` transporte le **compte observé** dans une source, quelle que soit l'identité à laquelle il se rattache.

## 1. Objectifs

- Gérer les **profils** (équivalents de groupes) d'un produit.
- Gérer les **comptes non utilisateurs** (comptes de service) rattachés à un **produit** : service `product-manager`.
- Gérer les **personnes** (identités humaines) et leurs **comptes utilisateurs** : service distinct `person-manager`.
- Définir les **types de compte** par la configuration du déploiement, sans modifier le code ni le schéma SQL.
- Alimenter les comptes de deux façons : **création par l'API ou l'interface** (avec ordre de provisioning) et **découverte** à partir de l'annuaire collecté.

## 2. Types de compte

Les types sont déclarés dans la configuration (variables d'environnement, ou valeurs Helm) :

| Propriété | Rôle |
|---|---|
| `name` | Nom du type (`service-account`, `employee`, ...) |
| `kind` | `NON_USER` (`product-manager`) ou `USER` (`person-manager`) |
| `pattern` | Expression régulière qui reconnaît un identifiant de compte ; le groupe nommé `product` (comptes non utilisateurs) ou `identity` (comptes utilisateurs) désigne le produit ou l'identité à corréler |
| `metadata` | Champs de métadonnées autorisés : `name`, `type` (`STRING`, ...), `required` |

Exemple de variables (`product-manager`) :

```text
ARC_ACCOUNTS_TYPES_0_NAME=service-account
ARC_ACCOUNTS_TYPES_0_KIND=NON_USER
ARC_ACCOUNTS_TYPES_0_PATTERN=svc-(?<product>[a-z0-9]+)-[a-z0-9]+
ARC_ACCOUNTS_TYPES_0_METADATA_0_NAME=owner
ARC_ACCOUNTS_TYPES_0_METADATA_0_TYPE=STRING
ARC_ACCOUNTS_TYPES_0_METADATA_0_REQUIRED=false
```

Les métadonnées sont stockées en **JSONB** dans PostgreSQL : ajouter un champ ne nécessite aucune migration.

### Comptes utilisateurs, matricules et contrats (`person-manager`)

- Le **matricule** est généré à la création d'une identité : `I<DDDDDD>` (séquence PostgreSQL). Il n'est pas saisi.
- Deux types de comptes utilisateurs sont configurés : `standard` (`I<DDDDDD>`, même valeur que le matricule) et `admin` (`A<DDDDDD>`, corrélé à l'identité `I<DDDDDD>` de même numéro).
- Deux gabarits optionnels par type : `identityTemplate` (matricule déduit des groupes capturés, ex. `I{number}`) et `identifierTemplate` (identifiant généré si le compte est créé pour une identité sans identifiant, ex. `A{number}`).
- Une identité porte des **contrats** dont les types (prestataire, RH, stagiaire...) et les métadonnées sont configurables (`ARC_CONTRACTS_TYPES_<n>_*`). Chaque contrat a un identifiant métier `(source, référence)` unique par entreprise et deux contrats du même type ne se chevauchent pas (document 15, §3 point 9).

### Périmètre des profils (TIER0, TIER1, TIER2)

Le périmètre est un attribut des **profils** (groupes) de `product-manager`, pas des comptes techniques. Il reprend le modèle d'administration en niveaux : TIER0 = infrastructure d'identité (annuaire, contrôleurs de domaine), TIER1 = serveurs et applications, TIER2 = postes et utilisateurs standard. Il est transmis à `arc-publisher` lors du provisioning du groupe. Un compte non utilisateur n'a qu'un type, un produit et des métadonnées.

## 3. Alimentation des comptes

```text
Annuaire --> agent (arc-agent-ad, arc-agent-openldap...) --> arc.sync.identity
                                                                          |
                                      +-----------------------------------+
                                      v                                   v
                              product-manager                     person-manager
                       (type NON_USER reconnu par motif)   (type USER reconnu par motif)

Console / API --POST /accounts--> product-manager | person-manager --ordre--> arc.orders (Kafka) | POST /orders (API) --> arc-publisher
```

Chaque agent (`arc-agent-ad`, `arc-agent-openldap`...) traduit lui-même les changements de son système et publie directement sur `arc.sync.*`. Les managers ne lisent que `arc.sync.*`.

- **Découverte** (`ARC_DISCOVERY_ENABLED=true`) : chaque événement de `arc.sync.identity` est comparé aux motifs des types. L'identifiant utilisé est le champ `name` (identifiant technique : `uid` LDAP, `sAMAccountName`), à défaut `displayName` lorsque `name` est un DN. Un compte reconnu est enregistré avec la source `DISCOVERED` ; s'il correspond à un produit ou à une identité existants, il y est corrélé, sinon il reste **non corrélé**. `POST /accounts/correlate` rejoue la corrélation (par exemple après la création du produit).
- **Création** : `POST /accounts` crée le compte et un ordre de provisioning à destination d'`arc-publisher` (source `API`).

### Modification directe de l'annuaire

Les agents relevant tout changement de leur système, une modification faite directement dans l'annuaire est publiée comme les autres. ARC ne l'annule pas et ne la bloque pas.

| Changement dans l'annuaire | Effet dans ARC | Où le voir dans la console |
|---|---|---|
| Compte créé | Enregistré avec la source `DISCOVERED` ; corrélé s'il correspond à une identité ou à un produit, sinon **non corrélé** | Accueil (lien « compte(s) non corrélé(s) ») ; **Comptes utilisateurs** et **Comptes applicatifs** (colonne « Origine », badge « non corrélé », filtre « Non corrélés », bouton de corrélation) ; guide « Traiter les comptes non corrélés » |
| Groupe (profil) créé hors ARC | Publié sur `arc.sync.entitlement` ; si aucun rôle ne le référence et qu'il n'est pas traité, écart `UNMANAGED_ENTITLEMENT` | **Habilitations > Écarts** (bouton « Traiter ») |
| Groupe supprimé hors ARC | Écart `DELETED_ENTITLEMENT` pour chaque groupe encore référencé par un rôle | **Habilitations > Écarts** (colonne « Rôles ») |
| Appartenance ajoutée hors ARC | Publiée sur `arc.sync.assignment` ; si aucun droit effectif ne la justifie, écart `UNJUSTIFIED_MEMBERSHIP` | **Habilitations > Écarts** |
| Appartenance retirée hors ARC | Si un droit effectif la justifiait, écart `REMOVED_MEMBERSHIP` | **Habilitations > Écarts** |
| Compte supprimé ou désactivé | Publié sur `arc.sync.identity` | Non visible |

#### Vue « Écarts »

`person-manager` consomme `arc.sync.entitlement` et `arc.sync.assignment` (si `ARC_DISCOVERY_ENABLED=true`) et conserve l'état observé de l'annuaire (tables de la migration `V10`). `GET /drifts` (lecture : `ARC_READER`, `ARC_PUBLISHER`, `ARC_ADMIN`) compare cet état aux rôles et aux droits effectifs et renvoie les écarts, du plus récent au plus ancien ; la console les affiche dans **Habilitations > Écarts**.

Règles :

- seuls les événements d'origine inconnue ou `external` comptent ; les écritures d'ARC (`arc-agent`) et les rattrapages (`catch-up`, `reconcile`) ne sont pas des écarts ;
- le calcul est fait à chaque requête, sans stockage des écarts (seuls sont mémorisés le traitement d'un groupe orphelin, décrit ci-dessous, et les exceptions acceptées) ;
- un écart d'appartenance se **retire**, s'**accepte en exception** (motif obligatoire) ou se **régularise** par une demande de droit (document 15, §5.5).

#### Traiter un groupe orphelin

Un groupe créé hors ARC et référencé par aucun rôle (écart `UNMANAGED_ENTITLEMENT`) se **traite** depuis la ligne de l'écart (bouton « Traiter », `ARC_ADMIN` ou `ARC_PUBLISHER`). Deux choix :

- **Rattacher à un produit** : le groupe devient un **profil adopté** du produit choisi (périmètre au choix, annuaire = système du groupe). `product-manager` l'enregistre par `POST /products/{produit}/profiles/adopt` (`ARC_ADMIN` ou `ARC_PUBLISHER`), **sans ordre de création** : le groupe existe déjà. Un profil adopté consomme le quota de groupes du produit, n'a pas de dates, et sa suppression le détache du produit sans supprimer le groupe de l'annuaire ;
- **Entité transverse** : le groupe est déclaré propre à l'entreprise, sans produit.

Dans les deux cas `person-manager` retient la décision (`PUT /entitlements/treatment`, migration `V11`) et le groupe n'est plus un écart. `DELETE /entitlements/treatment?system=&name=` l'annule : le groupe redevient un écart, le profil déjà créé sur le produit reste en place. `GET /entitlements` liste les groupes observés (hors supprimés) avec leur traitement.

L'administrateur peut, dans la même fenêtre ou plus tard depuis la liste « Groupes traités », **créer un rôle** qui délivre ce groupe : la modale de rôle s'ouvre préremplie (nom déduit du groupe, périmètre du profil, habilitation du groupe). Les groupes observés sont aussi proposés dans le sélecteur d'habilitations d'un rôle.

Limites :

- un groupe est rapproché d'un entitlement de rôle par son **nom** (sans tenir compte de la casse), pas par système ;
- le rattachement à un produit se fait en deux appels (`product-manager` puis `person-manager`) orchestrés par la console, sans transaction commune : ils sont idempotents, il suffit de relancer le traitement en cas d'échec entre les deux ;
- seuls les groupes observés depuis l'activation de la découverte sont connus ;
- l'agent AD ne renseigne pas `origin` : toute modification relevée dans AD apparaît avec une origine inconnue ;
- un membre AD est un DN alors qu'un compte est identifié par `sAMAccountName` : le rapprochement se fait sur le nom, le nom affiché ou la première valeur du DN, et reste imparfait.

### Annuaires cibles multiples

Un déploiement peut alimenter **plusieurs annuaires** (Active Directory, OpenLDAP, SCIM...). Le `targetSystem` d'un ordre n'est plus global : il vient de l'annuaire choisi.

- **Catalogue** : `arc.directories.targets[n].{id,label,type}` (variables `ARC_DIRECTORIES_TARGETS_0_ID=ad://AD01`, `..._0_LABEL`, `..._0_TYPE`). Le type (`AD`, `LDAP`, `SCIM`, `OTHER`) se déduit du schéma de l'identifiant (`ad://`, `ldap://`, `scim://`) s'il est omis. L'annuaire désigné par `ARC_PUBLISHER_TARGET_SYSTEM` existe toujours et reste l'**annuaire par défaut**. Lecture : `GET /directories` (`id`, `label`, `type`, `primary`) sur les deux managers.
- **Compte** : un type de compte peut désigner un annuaire (`arc.accounts.types[n].directory`, `ARC_ACCOUNTS_TYPES_0_DIRECTORY`) ; sans valeur, le compte va dans l'annuaire par défaut. L'annuaire est figé sur le compte à sa création (champ `directory`, migration `V6`) et sert de cible à tous ses ordres. Un identifiant restant unique, une même personne présente dans deux annuaires reçoit **deux comptes de deux types** différents.
- **Profil** (`product-manager`) : le profil porte son annuaire (`directory`, vide = défaut ; un annuaire inconnu est refusé par `400`) ; l'ordre de création du groupe lui est adressé.
- **Droits utilisateurs** (`person-manager`) : un type de compte qui désigne un annuaire ne reçoit que les entitlements de cet annuaire ; un rôle dont aucun entitlement n'est délivrable dans cet annuaire est refusé. Un type sans annuaire explicite accepte tous les entitlements (compatibilité).
- **Agents** : une instance par annuaire (`TARGET_SYSTEM`), qui ignore les ordres destinés à un autre. Il n'existe pas encore d'agent SCIM.

### Équipes

`person-manager` tient un **référentiel d'équipes** (donnée de référence, aucun ordre vers l'annuaire) : nom (`[a-z0-9][a-z0-9._-]{0,99}`, non modifiable), description, équipe parente facultative, **responsables** et **membres** (matricules d'identités existantes). Une identité peut appartenir à plusieurs équipes ; les cycles sont refusés, une équipe qui a des sous-équipes ne se supprime pas.

| Route | Rôle requis |
|---|---|
| `GET /teams`, `GET /teams/{nom}`, `GET /persons/{matricule}/teams` | `ARC_READER`, `ARC_PUBLISHER`, `ARC_ADMIN` |
| `POST /teams`, `PUT /teams/{nom}`, `DELETE /teams/{nom}` | `ARC_ADMIN` |
| `PUT` / `DELETE /teams/{nom}/members/{matricule}` et `/managers/{matricule}` (idempotents) | `ARC_ADMIN` |

Les demandes de droits et le traitement des écarts par un responsable d'équipe sont implémentés (document 15, § 5.5) : `person-manager` reconnaît l'appelant et les personnes qu'il dirige par `GET /me`. Les groupes `arc-manager-<équipe>`, le claim `teams` et le rôle de jeton `ARC_MANAGER` restent à faire (§ 5.3).

### Ordres, temporalité et annulation

Les managers ne connaissent pas l'annuaire cible : ils émettent des **ordres** métier (`CREATE` / `DELETE`, cible `IDENTITY` ou `ENTITLEMENT`) qui portent le **type de compte** (`accountType`) et, pour un profil, le **périmètre** (`scope`). L'agent associe lui-même chaque type de compte à sa branche d'annuaire (par exemple `standard` → `ou=Tier2`, `admin` → `ou=Tier0`), par sa configuration (`AD_ACCOUNT_TYPE_*_OU`, `ARC_AGENT_LDAP_ACCOUNT_TYPE_*_OU`). Un type que l'agent ne connaît pas est refusé.

**Canal d'émission** (`ARC_ORDERS_CHANNEL`) :

| Valeur | Comportement |
|---|---|
| `kafka` (défaut) | Le manager publie sur le topic `ARC_ORDERS_TOPIC` (`arc.orders`), clé = identifiant de l'ordre ; `arc-publisher` le consomme (`ARC_PUBLISHER_MODE=kafka` ou `both`). |
| `api` | Le manager appelle `POST /orders` (et `DELETE /orders/{id}`) d'`arc-publisher`, avec un jeton de compte de service. |

L'identifiant de l'ordre (UUID) est généré par le manager, ce qui permet de l'annuler quel que soit le canal.

**Temporalité** : un compte ou un profil porte une date de début et une date de fin facultatives (`startDate`, `endDate`, au format `yyyy-MM-dd`, fuseau `ARC_ORDERS_ZONE`, `UTC` par défaut).

- Ordre de création : `executeAt` = début (immédiat si le début est absent ou atteint).
- Ordre de suppression : `executeAt` = lendemain de la date de fin (le compte reste actif tout le jour de fin).
- `correlationId` : `account:<id>`, `account:<id>:end`, `account:<id>:delete`, `profile:<produit>:<profil>[:end|:delete]`.

**Annulation d'un ordre futur** (compte ou profil, `product-manager` et `person-manager`) :

| Action | Effet |
|---|---|
| `PUT .../dates` | Remplace les dates ; les ordres en attente sont annulés puis recalculés. |
| `POST .../cancel-pending` | Annule l'ordre en attente : si la création n'a pas eu lieu, elle est annulée et l'entité supprimée ; sinon la fin programmée est annulée. `409` s'il n'y a rien à annuler. |
| `DELETE` | Supprimer une entité dont la création est encore en attente annule l'ordre ; si elle est active, un ordre `DELETE` immédiat est émis. |

Routes : `/accounts/{identifiant}/dates`, `/accounts/{identifiant}/cancel-pending`, `/products/{produit}/profiles/{profil}/dates`, `/products/{produit}/profiles/{profil}/cancel-pending`. Côté `arc-publisher`, annuler un ordre déjà exécuté est sans effet (`409` par l'API, ignoré par la file) : l'annulation ne vaut que tant que l'ordre est `PENDING`.

## 4. Sécurité

`product-manager` et `person-manager` valident les jetons d'`arc-auth` comme décrit au document 13 (RS256, JWKS, `aud=arc`, rôles `ARC_READER`, `ARC_PUBLISHER`, `ARC_ADMIN`). Ils appellent `arc-publisher` avec un **compte de service** membre de `arc-publishers`.

## 5. Console web (`arc-console`)

- Formulaire de connexion → `POST /token` d'`arc-auth` (relayé par le serveur de la console). Le jeton est conservé dans le `sessionStorage` du navigateur.
- Le serveur de la console sert l'interface et relaie, sans état et sans CORS, les appels `/api/pm/*` (`product-manager`) et `/api/person/*` (`person-manager`) en transmettant l'en-tête `Authorization`.
- Les rôles du jeton ne servent qu'à afficher ou masquer les actions : **les API restent seules juges des droits**.
- Comptes et profils affichent leur période de validité (début, fin) et leur statut (création planifiée, actif, expiré) ; les dates se modifient et l'ordre en attente s'annule depuis l'interface.
- **Accueil** : une tuile par thématique (Collaborateurs, Produits, Organisation, Habilitations, Configuration, Aide) avec les volumes (identités, comptes, produits, rôles, activités) et un lien vers les comptes non corrélés ; le menu de gauche suit le même regroupement. Les vues **Équipes** (liste, fiche avec responsables et membres, création et modification par les administrateurs, équipes d'une identité dans sa fiche) et **Annuaires** (annuaires cibles et annuaire par défaut) sont disponibles ; le choix de l'annuaire d'un profil apparaît à sa création lorsqu'il y en a plusieurs, et une colonne « Annuaire » figure sur les comptes, les profils et les types.
- **Quotas** : depuis le **Catalogue**, le bouton « Quotas » d'un produit affiche l'usage et, pour un administrateur, permet de fixer ou supprimer une règle ; un responsable y demande une augmentation. La vue **Quotas** (groupe Produits) regroupe les informations non lues, les demandes d'augmentation (validation ou refus par l'administrateur) et les valeurs par défaut des nouveaux produits (document 15, § 4.1).
- **Thèmes** : « classique » (clair ou sombre selon le système) et « cyber » (style consoles de cybersécurité), au choix de l'utilisateur ; contrastes supérieurs à 7 : 1, focus visible, respect de `prefers-reduced-motion` et `prefers-contrast`.
- **Langue** : français ou anglais, au choix de l'utilisateur (bouton en bas du menu et sur la page de connexion) ; la langue du navigateur sert de défaut, le choix est mémorisé et la page se recharge au changement. Les textes de l'interface sont traduits, les données et messages renvoyés par les API restent dans leur langue d'origine.
- **Guides** : un guide par profil dans Aide → Guides (document 17).
- En-têtes `Content-Security-Policy` stricts, aucune donnée injectée par `innerHTML`.

## 6. Ports de démonstration

| Service | Port |
|---|---|
| `product-manager` | 8080 |
| `arc-publisher` | 8081 |
| `arc-auth` | 8082 |
| `person-manager` | 8083 |
| `arc-console` | 3000 |
