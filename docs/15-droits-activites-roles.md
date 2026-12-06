# 15 — Droits : activités, rôles et assignations

> **Statut : proposition de conception, non implémentée.** Elle prolonge les documents 13 (authentification) et 14 (comptes et console) et reprend le vocabulaire du document 01 (§5 et §6, rôles et entitlements). Rien de ce qui suit n'existe encore dans le code ; les points à trancher sont listés en section 8.

## 1. Constat

- Ce que `product-manager` appelle **profil** est aujourd'hui **un seul groupe** d'annuaire (un *entitlement*), créé avec son périmètre (TIER0 à TIER2). Aucun objet ne regroupe plusieurs groupes, ni ne relie un groupe à une identité ou à un compte.
- Un compte créé par ARC (`standard`, `admin`) existe dans l'annuaire mais **n'a aucun droit** : `arc-auth` refuse tout identifiant sans l'un des trois groupes `arc-admins`, `arc-publishers`, `arc-readers`. On ne peut donc pas se connecter à ARC avec un compte qu'ARC a lui-même créé.
- Les trois rôles d'`arc-auth` sont **globaux** : pas de périmètre par produit, par type de compte ou par niveau d'administration.

Il manque un modèle pour **donner des droits** (à une identité ou à une application), de façon traçable, datée et annulable, avec les mêmes garanties que les comptes et les groupes (ordres, `startDate` / `endDate`, annulation d'un ordre en attente).

## 2. Modèle proposé

```mermaid
flowchart LR
    subgraph PM["product-manager : offre"]
        P[Produit] --> G["Entitlement (groupe d'annuaire)"]
    end
    subgraph IM["person-manager : demande"]
        A[Activité] -->|"rôle + type de compte"| R[Rôle]
        R --> E["Référence d'entitlement"]
        I[Identité] -->|assignation| A
        I -->|"assignation directe (exception)"| R
    end
    E -. "relevés par arc.sync.entitlement" .-> G
```

| Terme | Définition | Porté par |
|---|---|---|
| **Entitlement** (groupe) | Un groupe d'un annuaire cible : système + nom, remonté par les agents sur `arc.sync.entitlement`. C'est ce que la console de `product-manager` appelle aujourd'hui « profil ». | `product-manager` (création), agents (relevé) |
| **Rôle** | Ensemble cohérent d'entitlements, éventuellement de **plusieurs produits**. Son périmètre (TIER0 à TIER2) est le plus élevé de ses entitlements ; il peut porter en plus un niveau de sensibilité. C'est l'équivalent du « rôle » du document 01. | `person-manager` **exclusivement** |
| **Activité** | Fonction métier regroupant des rôles, éventuellement de plusieurs produits, chacun avec le **type de compte** sur lequel il est délivré. | `person-manager` |
| **Assignation** | Un sujet (identité ou compte applicatif) reçoit un rôle sur un type de compte, avec des dates facultatives. | `person-manager` ou `product-manager` selon le sujet |

Le produit décrit **ce qui existe** (les entitlements, l'offre) ; le rôle et l'activité décrivent **ce que fait une personne** (la demande). Les deux évoluent à des rythmes et par des équipes différentes, ce qui justifie de les garder dans deux services distincts : `product-manager` ne connaît ni rôle ni activité.

Les « profils » actuels de `product-manager` ne changent pas : ce sont des entitlements. Les rôles sont une couche ajoutée au-dessus, entièrement dans `person-manager`, sans migration ni changement du contrat de `product-manager`. Un rôle peut ne contenir qu'un seul entitlement, mais n'y est pas réduit.

## 3. Côté identités (`person-manager`)

1. Un **rôle** est défini dans `person-manager` : un nom, une liste d'entitlements choisis parmi ceux relevés sur `arc.sync.entitlement` (tous produits confondus), un périmètre déduit. Une **activité** est une liste de lignes `(rôle, type de compte)`.
2. Assigner une activité à un contrat d'une identité produit des **assignations effectives**, une par couple `(rôle, type de compte)`. Chacune génère un ordre d'ajout aux groupes du rôle sur le compte de l'identité du type demandé.
3. **Cohérence avec le périmètre** : le périmètre du rôle (le plus élevé de ses entitlements) restreint les types de compte possibles (par exemple TIER0 ⇒ compte `admin` uniquement). La table est portée par la configuration, comme les types de compte. Une ligne d'activité incohérente est refusée à la saisie.
4. **Dédoublonnage par comptage de références** : si deux activités contiennent le même rôle sur le même type de compte, un seul ordre d'ajout est émis (passage de 0 à 1) et le retrait n'est émis que lorsque plus aucune source ne le porte (passage de 1 à 0). Retirer une activité ne doit jamais révoquer un droit encore justifié par une autre.
5. **Sources d'une assignation** : `ACTIVITY` (via une activité d'un contrat), `DIRECT` (exception, à justifier) et `DISCOVERED` (appartenance relevée dans l'annuaire sans passer par ARC, comme pour les comptes découverts). La source `ACTIVITY` référence le contrat porteur (point 8).
6. **Dates** : les assignations portent `startDate` et `endDate`, avec la même sémantique que les comptes (document 14 §3) : création à la date de début, retrait le lendemain de la date de fin, `cancel-pending` tant que l'ordre n'est pas exécuté.
7. **Compte absent : il est créé.** Une assignation validée est un droit acquis : si elle exige un type de compte que l'identité n'a pas (par exemple `admin`), le compte est **provisionné automatiquement** par un ordre `IDENTITY` de création, émis avant l'ordre d'appartenance (même date d'exécution, ordre garanti par la clé de partition de l'identité). Une activité qui contient un rôle d'administration donne donc à l'identité son compte `admin` sans geste supplémentaire.
   - Le compte créé porte la source `ACTIVITY` (ou `DIRECT`) et le même comptage de références que l'assignation : il est **désactivé puis supprimé** quand plus aucune assignation ne l'exige, jamais avant (le retrait suit la règle de la fin de date, document 14 §3).
   - La validation (sensibilité du rôle) porte sur l'assignation ; elle couvre implicitement la création du compte, qui n'a pas de validation propre.
   - Le type de compte doit exister dans la configuration ; sinon la ligne d'activité est refusée à la saisie, pas à l'exécution.
8. **Les droits suivent les contrats.** Les activités (et les rôles directs) sont portées par un **contrat** de l'identité, pas par l'identité seule : leurs dates sont bornées par celles du contrat (`startDate` du contrat, retrait le lendemain de sa `endDate`). Une identité peut avoir plusieurs contrats, et ses droits à une date donnée sont **l'union des droits des contrats actifs à cette date** :
   - **Contrats successifs** (l'un se termine, l'autre commence plus tard) : à la fin du premier, ses activités et rôles tombent et les droits qu'ils justifiaient sont retirés (ordres `REMOVE`) ; au début du second, ses propres activités et rôles produisent leurs ordres `ADD`. Entre les deux, l'identité n'a que les droits sans contrat (exceptions `DIRECT`, découverts).
   - **Contrats en biseau** (chevauchement de contrats de **types différents**, par exemple un employé qui est aussi prestataire ; deux contrats du même type ne peuvent pas se chevaucher, point 9) : pendant le chevauchement, les droits des deux contrats sont **cumulés**. Un droit présent dans les deux contrats n'est ni dupliqué ni retiré à la fin du premier : le comptage de références (point 4) compte une source par contrat, et le retrait n'est émis que lorsque le dernier contrat qui le porte s'achève.
   - **Contrats contigus** (le second commence le lendemain de la fin du premier) : un droit commun aux deux n'est pas retiré puis recréé ; le calcul se fait sur la frise des dates, pas contrat par contrat, et n'émet que la différence entre deux dates consécutives.
   - Le compte provisionné pour un droit (point 7) suit la même règle : il n'est désactivé que lorsque plus aucun contrat actif n'exige son type.
   - Modifier les dates d'un contrat (prolongation, raccourcissement, annulation) recalcule la frise de l'identité et annule ou replanifie les ordres en attente (`cancel-pending`) ; seule la différence est émise.
9. **Identifiant métier du contrat.** Un contrat est identifié par le couple `(source, reference)`, unique par entreprise. La `reference` est obligatoire (100 caractères au plus) et fournie par la source (RH, achats...) ; la `source` est facultative. Ni l'une ni l'autre ne change après la création (`400`).
   - **Prolonger ou raccourcir** un contrat est une **modification du même contrat**, qui garde sa référence ; un **nouveau contrat** reçoit une **nouvelle référence**. Une référence déjà utilisée est refusée (`409`). Les contrats existants à la mise en place ont reçu la référence `CT-<id>`.
   - **Upsert pour les flux RH** : `PUT /persons/{matricule}/contracts` crée le contrat si le couple est inconnu (`201`), sinon le met à jour (`200`) ; une référence portée par une autre personne est refusée (`409`). `GET /contracts?reference=` retrouve un contrat, dans toutes les sources si `source` est omis.
   - **Pas de chevauchement entre contrats du même type** pour une même personne (`409`) ; le chevauchement de types différents reste permis (biseau ci-dessus).

### 3.1 Le rôle porte son type de compte et le cycle de vie du compte

Un rôle déclare **le type de compte qu'il délivre** (`standard`, `admin`, …) ; l'annuaire cible en découle, le type étant lui-même rattaché à un annuaire (AD, OpenLDAP…). Les lignes d'activité et les assignations directes n'ont donc plus besoin de préciser le type : il est repris du rôle (il reste possible de le fournir, à condition qu'il soit autorisé par le périmètre et accepte un entitlement du rôle). Quand une identité reçoit un rôle, elle obtient le profil **et** le compte du type associé si elle ne l'a pas encore.

Le rôle porte aussi la **règle de cycle de vie** du compte, en jours calendaires autour des dates de droit (début D, dernier jour F). Toute valeur absente prend son défaut :

| Paramètre | Sens | Défaut |
|---|---|---|
| `createLeadDays` (x) | le compte est créé x jours avant D, et ses droits lui sont donnés dès lors | 0 |
| `enableLeadDays` (y) | le compte est activé y jours avant D ; y ≤ x | x |
| `disableDelayDays` (a) | le compte est désactivé a jours après F ; a ≤ b | b |
| `deleteDelayDays` (b) | le compte est supprimé b jours après F | 0 |

- Si y < x, le compte est créé à D−x avec ses droits mais **reste désactivé** jusqu'à D−y. Symétriquement, entre F+a et F+b il est désactivé mais conservé : c'est la **période de grâce** (maintien temporaire du compte, restitution du matériel, etc.).
- Plusieurs rôles ou contrats portant le même compte : le compte est créé et activé à la **plus précoce** des dates, désactivé et supprimé à la **plus tardive**. Un rôle qui réapparaît pendant la période de grâce réactive le compte au lieu d'en recréer un.
- Quand plus aucun rôle ne justifie le compte (retrait anticipé, fin de contrat), la règle du dernier rôle s'applique : suppression immédiate si b = 0, sinon désactivation à aujourd'hui + a − 1 et suppression à aujourd'hui + b − 1.
- Activer et désactiver sont des ordres `MODIFY` portant l'attribut `accountEnabled` (`true` / `false`) ; la création d'un compte encore désactivé ajoute `accountEnabled=false`. L'agent AD le traduit en `userAccountControl` (512 / 514) ; l'agent OpenLDAP pose ou retire un attribut de verrou configurable (`disable-attribute`, par défaut `pwdAccountLockedTime`).
- Un type de compte ne peut pas être changé sur un rôle déjà utilisé.

Limite connue : l'activation d'un compte AD exige un mot de passe conforme à la politique du domaine, non géré ici ; les ordres d'activation et de désactivation n'ont pas été éprouvés sur un AD ou un Apache DS réel.

## 4. Côté produits (`product-manager`)

**Avis : `product-manager` n'a ni rôle ni activité. Il assigne directement des entitlements de son propre produit à ses comptes applicatifs.**

| | Identités | Produits (comptes applicatifs) |
|---|---|---|
| Sujet de l'assignation | une identité humaine | un compte applicatif |
| Regroupement | activité puis rôle (fonction métier) | aucun : un compte applicatif reçoit directement des entitlements **de son produit** |
| Type de compte | choisi (`standard`, `admin`) selon le périmètre | pratiquement fixe (`service-account`) |
| Qui décide | équipe métier / RH / responsable hiérarchique | propriétaire du produit |
| Validation | selon la sensibilité du rôle (périmètre de ses entitlements) | le propriétaire du produit, plus un contrôle sur le périmètre |

Une activité décrit le travail d'une personne ; une application n'en a pas. Le regroupement d'entitlements en rôles relève de la gestion des identités et n'a pas sa place dans le service qui décrit les produits. En revanche la brique « assignation datée avec ordre annulable » est identique pour les deux sujets et gagne à être mutualisée dans le contrat d'ordre (section 6).

Règle de périmètre commune : un compte applicatif ne reçoit un entitlement TIER0 que si son produit est lui-même déclaré TIER0.

**Profil adopté.** Un produit peut aussi porter un groupe qui existait déjà dans l'annuaire : le traitement d'un groupe orphelin (document 14, « Traiter un groupe orphelin ») le rattache à un produit par `POST /products/{produit}/profiles/adopt`. Le profil est marqué `adopted` (migration `V9` de `product-manager`) : aucun ordre de création n'est émis, il consomme le quota de groupes du produit, il n'a pas de dates, et sa suppression le détache sans supprimer le groupe. Un administrateur peut ensuite créer un rôle qui délivre ce groupe ; le rôle reste dans `person-manager`.

### 4.1 Comptes non humains : cycle de vie du produit et quotas (fait)

Un compte non humain suit le cycle de vie de son produit : il naît avec lui, et la suppression du produit déprovisionne ses comptes applicatifs et ses profils (les comptes simplement découverts sont détachés, pas supprimés). Dans son périmètre (claim `products`), le responsable du produit peut créer des comptes, dans la limite de **quotas portés par le produit** et gérés en base (`quota`, `quota_default`, `quota_request`, `quota_notification`, migration V7).

| Élément | Règle |
|---|---|
| Nature | `ACCOUNT` (nombre de comptes applicatifs) ou `GROUP` (nombre de groupes de sécurité, c'est-à-dire de profils du produit) |
| Portée | type de compte (comptes seulement) et annuaire cible, tous deux facultatifs |
| Critère absent | la règle est plus générique : elle vaut pour tous les types ou tous les annuaires |
| Plusieurs règles applicables | la plus fine s'applique : type renseigné (2 points) + annuaire renseigné (1 point) ; le type l'emporte donc sur l'annuaire en cas d'égalité. Une règle plus fine peut être plus stricte comme plus large |
| Aucune règle applicable | pas de limite |
| Quota atteint | la création est refusée (`409`) pour **tout le monde**, administrateur compris |
| Modification | seul `ARC_ADMIN` fixe, change ou supprime un quota |

Un compte ou un groupe sans annuaire explicite compte dans l'annuaire par défaut. Remplacer un profil existant (même nom) ne consomme pas de quota de groupe.

**Information et demandes.** Le responsable est informé (notifications `REACHED` quand une création atteint la limite, `REFUSED` quand une création est refusée ; `INCREASED` ou `REJECTED` après décision), sans doublon tant qu'une notification non lue de même type et de même portée existe. Il peut demander une augmentation sur une règle existante (nouvelle limite supérieure à l'actuelle, une seule demande en attente par portée) ; l'administrateur la valide (avec la limite demandée ou une autre) ou la refuse, avec un commentaire.

**Valeurs par défaut.** L'administrateur définit des quotas par défaut, copiés dans chaque produit **à sa création** ; les produits existants ne sont pas modifiés.

| Point d'accès (`product-manager`) | Rôle |
|---|---|
| `GET /products/{p}/quotas` (usage) ; `PUT` / `DELETE` | lecture selon le périmètre ; écriture `ARC_ADMIN` |
| `GET` / `PUT` / `DELETE /quota-defaults` | lecture tous rôles ; écriture `ARC_ADMIN` |
| `POST` / `GET /products/{p}/quota-requests`, `GET /quota-requests` | création : périmètre d'écriture du produit |
| `POST /quota-requests/{id}/approve` ou `/reject` | `ARC_ADMIN` |
| `GET /quota-notifications`, `POST /products/{p}/quota-notifications/{id}/read` | selon le périmètre |

Limites : le quota de groupes compte les profils du produit (pas de modèle d'appartenance) ; la vérification précède l'enregistrement sans verrou, deux créations simultanées peuvent dépasser la limite d'une unité ; les quotas ne s'appliquent pas aux comptes découverts ou corrélés dans l'annuaire.

## 5. Droits d'accès à ARC

Proposition : **ARC utilise son propre modèle**. Le produit « ARC » de `product-manager` porte les trois entitlements d'`arc-auth` ; `person-manager` définit trois **rôles** qui les référencent :

| Rôle (`person-manager`) | Entitlement (produit ARC) | Rôle du jeton (`arc-auth`) |
|---|---|---|
| `admin` | `arc-admins` | `ARC_ADMIN` |
| `publisher` | `arc-publishers` | `ARC_PUBLISHER` |
| `reader` | `arc-readers` | `ARC_READER` |

- `arc-auth` reste **sans état et inchangé** : il lit les groupes et en déduit les rôles. Il n'y a pas de seconde source de vérité pour les droits.
- Se connecter avec un compte créé par ARC devient possible : il suffit que le rôle soit assigné à ce compte par une activité ou une assignation directe.
- **Le niveau d'ARC est une décision de configuration, pas une règle figée.** Celui qui administre ARC peut créer des rôles et des comptes ; plus ARC est administrateur d'annuaire, plus il est critique. Deux postures, au choix :
  1. **ARC plafonné (par exemple TIER1 maximum)** : le niveau du produit ARC et de ses entitlements est déclaré dans la configuration. ARC ne reçoit et ne délivre aucun rôle au-dessus du plafond. C'est la posture la plus simple : ARC ne touche pas à la couche TIER0.
  2. **Délégation à un agent dédié TIER0** : ARC (publisher, managers, console) reste TIER1 ; seul l'**agent déporté** qui exécute réellement les ordres sur l'annuaire TIER0 est TIER0, dans une zone dédiée (annuaire, réseau et compte de service propres). Les ordres TIER0 transitent par un topic et un groupe de consommateurs séparés, que seul cet agent lit. L'agent applique ses propres contrôles (allow-list de groupes et d'OU, vérification de la signature de l'ordre) et reste donc le dernier juge, même si ARC est compromis.
  - Dans les deux cas, la règle de la section 3 s'applique : un rôle TIER0 ne se délivre que sur un compte `admin`, et jamais un compte `standard` administrateur d'ARC. Le niveau minimal du compte exigé pour se connecter à ARC avec le rôle `admin` suit le niveau retenu pour ARC.
- **Amorçage et reprise** : le groupe `arc-admins` d'amorçage reste géré à la main dans l'annuaire (compte de secours), faute de quoi la perte du droit d'administration ne serait pas rattrapable depuis ARC.
- **Granularité fine** : elle ne passe pas par les trois groupes globaux. Les API restent seules juges des droits, la console ne fait qu'afficher ou masquer.

### 5.1 Persona `ARC_OWNER` : responsable de produits (fait)

Un **responsable** voit et manipule **uniquement les produits dont il répond**. Le périmètre voyage dans le jeton, sans seconde source de vérité :

- **Groupes** : un groupe d'annuaire par produit, `arc-owner-<produit>` (le suffixe est le nom exact du produit ; le préfixe est configurable, `ARC_AUTH_ROLE_OWNER_GROUP_PREFIX`). Être membre d'au moins un de ces groupes donne le rôle `ARC_OWNER`.
- **Jetons** : `arc-auth` ajoute le claim `roles` (`ARC_OWNER`) et le claim `products` (liste des produits). Le claim n'apparaît que s'il n'est pas vide.
- **`product-manager`** applique le périmètre :

| Action | Responsable de `DressMe` |
|---|---|
| Lire / modifier un produit, ses profils, ses comptes applicatifs | Oui, sur `DressMe` seulement |
| Produit hors périmètre en lecture | `404` (son existence n'est pas révélée) |
| Produit visible mais non modifiable (cumul avec `ARC_READER`) | `403` |
| Créer ou supprimer un produit, rejouer la corrélation globale | `403` (réservé à `ARC_PUBLISHER` / `ARC_ADMIN`) |
| Créer un compte | Produit explicite obligatoire, dans son périmètre |
| Comptes non corrélés | Invisibles |
| `person-manager` | Refusé (`403`) |

- Cumul avec `ARC_READER` : lecture de tout, écriture limitée à ses produits.
- **Console** : un responsable seul ne voit que les onglets Produits et Comptes applicatifs ; le produit d'un compte se choisit dans une liste fermée de ses produits.

### 5.2 Périmètre d'identités (ouvert)

La même notion de responsable est voulue sur un **périmètre d'identités** pour `person-manager`, sans choix arrêté. Options :

1. **Liste d'identités** portée par le jeton : simple, mais ingérable au-delà de quelques dizaines.
2. **Critère** : département, type de contrat, unité organisationnelle ; un claim `perimeters` décrit le critère et `person-manager` filtre. Plus léger, il demande que ces attributs soient fiables dans le référentiel.
3. **Hiérarchie** : le responsable hérite des identités de son équipe (manager et subordonnés), au prix d'un référentiel hiérarchique.

Le mécanisme (groupes d'annuaire `arc-perimeter-<critère>` lus par `arc-auth`, jugement dans l'API) serait identique à celui des produits. À trancher avant le codage.

> **Proposition** : le critère est l'**équipe** (option 2, §5.3). Le responsable d'équipe étend ainsi le même mécanisme aux identités.

### 5.3 Persona `ARC_MANAGER` : responsable d'équipe (conception ; l'état d'implémentation est au §5.5)

Un **responsable d'équipe** voit et manipule **uniquement les identités de ses équipes**, et valide les demandes de ses collaborateurs. Le terme générique est **équipe ou organisation** : un regroupement d'identités, éventuellement hiérarchique (service, direction, entité).

- **Modèle d'équipe** (dans `person-manager`, **implémenté**, document 14 « Équipes ») : un nom, un parent facultatif, une liste de membres (matricules), une liste de responsables. Une identité peut appartenir à plusieurs équipes. L'appartenance est une **donnée du référentiel**, pas un droit d'accès : elle ne produit aucun ordre vers l'annuaire. Les écritures sont réservées à `ARC_ADMIN`.
- **Groupes** : un groupe d'annuaire par équipe, `arc-manager-<équipe>` (préfixe configurable, comme `ARC_AUTH_ROLE_OWNER_GROUP_PREFIX`). Le membre d'au moins un groupe reçoit le rôle `ARC_MANAGER`.
- **Jetons** : `arc-auth` ajoute le claim `roles` (`ARC_MANAGER`) et le claim `teams` (liste des équipes, comme `products`).
- **Périmètre hérité** : un responsable voit aussi les sous-équipes de ses équipes (choix à confirmer, §8 point 8).
- **`person-manager`** applique le périmètre :

| Action | Responsable de l'équipe `Finance` |
|---|---|
| Lire une identité, ses contrats, comptes, assignations et droits effectifs | Oui, pour les membres de `Finance` seulement |
| Identité hors périmètre en lecture | `404` (son existence n'est pas révélée) |
| Assigner une **activité** à un membre, poser des dates, annuler un ordre en attente | Oui, sur le contrat du membre |
| Assigner un **rôle direct** (exception) | `403` (réservé à `ARC_PUBLISHER` / `ARC_ADMIN`) |
| Activité contenant un rôle TIER0 ou à validation supérieure | La demande remonte au niveau suivant (§5.4) ; pas d'assignation directe |
| Valider ou refuser une demande d'un membre | Oui, sauf la sienne |
| Créer une identité ou un contrat, créer ou modifier un rôle, une activité | `403` |
| `product-manager` | Lecture seule avec `ARC_READER`, sinon refus (`403`) |
- Cumul avec `ARC_READER` : lecture de tout, écriture limitée à ses équipes. Cumul avec `ARC_OWNER` : ses produits en plus.
- **Console** : l'espace *Organisation → Équipes* liste ses équipes et leurs membres ; les identités hors périmètre ne sont pas listées.
- C'est le « Responsable métier » du document 01 (§8.1, §8.3), avec pour périmètre une équipe.

### 5.4 Persona `ARC_USER` : collaborateur en libre-service (conception ; l'état d'implémentation est au §5.5)

Un **collaborateur** accède à **ses propres informations** et peut **demander des droits**. C'est le « Demandeur de droits » du document 01 (§8.1).

- **Rattachement du jeton à l'identité** : le sujet du jeton (`sub`) est l'identifiant d'un compte utilisateur ; `person-manager` en déduit l'identité par la corrélation des comptes (document 14 §3). Un compte non corrélé n'a pas d'espace personnel. Aucun identifiant d'identité ne circule dans l'URL : l'API se résout à partir du jeton, ce qui interdit de lire un tiers.
- **Rôle `ARC_USER`** : donné par le groupe `arc-users`. Pour qu'une personne puisse se connecter avec un compte créé par ARC (§1), l'appartenance à `arc-users` est délivrée par un rôle de base inclus dans l'activité d'accueil de chaque contrat, sans validation (les noms exacts sont à fixer à la mise en œuvre).
- **Catalogue demandable** : seule une activité marquée `requestable` peut être demandée. On demande une **activité**, jamais un rôle : le rôle direct reste l'exception du gestionnaire.

| Action | Collaborateur |
|---|---|
| Lire sa fiche, ses contrats, ses comptes, ses assignations et ses droits effectifs | Oui, les siens uniquement |
| Lire l'identité ou les droits d'un tiers | `404` |
| Créer une demande d'activité (motif, dates facultatives dans son contrat) | Oui |
| Annuler sa demande tant qu'elle est `PENDING` | Oui |
| Valider sa propre demande | `403` |
| Assigner directement un rôle ou une activité | `403` |

**Demande de droits** :

```mermaid
stateDiagram-v2
    [*] --> PENDING : le collaborateur demande
    PENDING --> APPROVED : validation (niveau final)
    PENDING --> REJECTED : refus motivé
    PENDING --> CANCELLED : annulation par le demandeur
    APPROVED --> [*] : assignation créée
```

- **Validation** : le responsable d'équipe valide (niveau 1). Si l'activité contient un rôle sensible, la demande continue vers un gestionnaire, puis un administrateur, selon `validationLevels` (document 01 §14). **Pas d'auto-validation** : le valideur ne peut pas être le demandeur, même s'il cumule les rôles. Sans responsable d'équipe, la demande est portée par un gestionnaire.
- **Effet** : une demande validée crée une assignation `ACTIVITY` sur le contrat du demandeur, avec les dates demandées ; tout le reste (ordres, comptage de références, création du compte manquant, §3) est inchangé. Tant que la demande est `PENDING`, aucun ordre n'est émis.
- **Trace** : chaque transition conserve l'acteur, la date et le motif (document 01 §14.4).
- **API (esquisse)** : `GET /me`, `GET /me/rights`, `GET /me/requests`, `POST /me/requests`, `DELETE /me/requests/{id}` pour le collaborateur ; `GET /requests?status=PENDING`, `POST /requests/{id}/approve` et `/reject` pour les valideurs, filtrées par périmètre.
- **Console** : *Mon espace* (fiche, comptes, droits) et *Mes demandes*; pour un responsable, une liste de demandes à valider.

### 5.5 Demandes, écarts et droits applicatifs : ce qui est implémenté

**Demandes de droits** (`person-manager`, fonction `roles-activities`). Le catalogue demandable est ouvert à tout appelant authentifié (`GET /requestable`) ; `GET /me` donne le matricule rapproché, les équipes dirigées et les personnes dont l'appelant répond.

| Route | Effet |
|---|---|
| `POST /requests` | crée une demande de **rôle ou d'activité** (exclusifs), avec motif, dates facultatives et, si besoin, `contractId` |
| `GET /requests?status=`, `GET /requests/{id}` | demandes visibles : toutes pour un gestionnaire, sinon les siennes et celles de ses personnes |
| `GET /requests/contracts?employeeId=` | contrats parmi lesquels choisir celui qui porte la demande |
| `POST /requests/{id}/approval`, `/rejection`, `/cancellation` | valide le niveau en attente, refuse (commentaire obligatoire), retire une demande en attente |

- **Qui demande pour qui** : un gestionnaire ou un administrateur pour n'importe qui, un **responsable d'équipe pour les membres de ses équipes**, chacun **pour lui-même** (la demande passe alors d'abord par son responsable). Le collaborateur demande donc un rôle, et non seulement une activité.
- **Niveaux de validation** : `TEAM_MANAGER` (un responsable de la personne, à défaut un gestionnaire), `PUBLISHER` (gestionnaire), `ADMIN` (administrateur), selon la sensibilité du rôle. Seul un administrateur valide sa propre demande.
- **Contrat porteur** : sans `contractId`, la demande est portée par l'unique contrat de la personne, ou par le seul contrat en cours ; sinon `400` liste les contrats possibles.
- **Effet** : au dernier niveau, l'assignation est créée sur le contrat (§3) ; aucun ordre n'est émis tant que la demande est en attente.

**Écarts traitables** (document 14, « Vue Écarts »). Un écart d'appartenance n'est plus seulement affiché ; il se traite de trois façons :

| Action | Route | Qui |
|---|---|---|
| **Retirer** le membre du groupe (ordre de retrait) | `POST /drifts/removal` | gestionnaire, administrateur, ou responsable de la personne |
| **Accepter en exception**, avec un motif obligatoire (l'écart n'est plus signalé) ; levée par `DELETE /drifts/exception` | `POST /drifts/exception` | gestionnaire, administrateur |
| **Régulariser** : créer une demande de droit qui justifie l'appartenance (`POST /requests` avec le système, le groupe et le membre de l'écart) ; l'écart indique alors la demande en attente | `POST /requests` | selon les règles des demandes |

`GET /me/drifts` donne à un responsable les écarts des personnes qu'il dirige ; `GET /drifts/exceptions` liste les exceptions acceptées.

**Droits des comptes applicatifs** (`product-manager`). Le responsable d'un produit (ou un gestionnaire) affecte directement à un compte de son produit les profils de ce produit, sans rôle ni activité : `GET` et `POST /accounts/{identifiant}/profiles`, `DELETE /accounts/{identifiant}/profiles/{profil}`. L'affectation est datée (début jamais avant celui du compte) et ses ordres sont annulables ; retirer un profil dont l'ordre d'ajout n'est pas parti l'annule, sinon un retrait du groupe est ordonné.

**Criticité des profils** (`product-manager`). Un profil porte une criticité dans son produit, de `C0` (le plus sensible, comme TIER0) à `C3` ; deux profils de même criticité sont équivalents et un profil sans criticité n'est pas classé. Elle se fixe par `PUT /products/{produit}/profiles/{profil}/criticality` (`null` retire le classement).

## 6. Ordres et flux

Les ordres actuels portent des entités (`IDENTITY`, `ENTITLEMENT`). Une assignation est un troisième cas :

| Champ | Valeur |
|---|---|
| `target` | `ASSIGNMENT` (nouveau) |
| `action` | `ADD` ou `REMOVE` (appartenance) |
| `accountType`, `accountId` | compte visé ; l'agent en déduit la branche d'annuaire comme aujourd'hui |
| `groups` | groupes résolus à partir du rôle (système cible + nom) |
| `executeAt`, `correlationId` | comme les autres ordres ; `assignment:<sujet>:<rôle>:<type>[:end]` |

- **Résolution des groupes** : `person-manager` connaît déjà les entitlements par `arc.sync.entitlement` ; il n'interroge pas la base de `product-manager` et **aucun nouveau topic n'est nécessaire**. Les rôles lui appartiennent : il les résout lui-même en groupes (un entitlement supprimé de l'annuaire est signalé sur chaque rôle qui le contient). Les ordres portent les groupes déjà résolus, ce qui laisse `arc-publisher` et les agents sans connaissance métier.
- **Évolution d'un rôle** : quand les entitlements d'un rôle changent, `person-manager` recalcule les assignations effectives des identités concernées et n'émet que la **différence**.
- **Périmètre des entitlements** : le niveau (TIER0 à TIER2) doit figurer dans l'événement d'entitlement ou être déduit de la branche d'annuaire ; à vérifier dans le contrat actuel de `arc.sync.entitlement`, car le périmètre du rôle en dépend.
- **Dérive** : les appartenances ajoutées directement dans l'annuaire remontent par `arc.sync.assignment`, jamais supprimées automatiquement ; `person-manager` les compare aux droits effectifs et les restitue dans la vue « Écarts » (document 14, « Modification directe de l'annuaire »).

## 7. Avis

1. **Garder deux modèles, pas un seul.** Offre (produit, entitlement) et demande (identité, activité, rôle) se séparent proprement. Mettre les rôles et activités dans `product-manager` ferait connaître les populations à celui qui ne doit parler que de produits. Contrepartie acceptée : un rôle peut mêler des entitlements de plusieurs produits, donc le propriétaire d'un produit ne définit pas « ses » rôles ; sa garantie reste le périmètre de ses entitlements et la validation à l'assignation.
2. **Le type de compte appartient à la ligne d'activité**, pas à l'assignation : c'est ce qui rend vérifiable la règle de périmètre (TIER0 ⇒ `admin`) au moment de définir l'activité plutôt qu'à chaque attribution.
3. **Pas de droits stockés dans `arc-auth`.** L'annuaire reste la source des droits d'accès d'ARC ; ARC se contente de les y provisionner par ses propres rôles (côté `person-manager`).
4. **Le comptage de références est indispensable**, sinon la suppression d'une activité révoque des droits encore légitimes. C'est le point le plus facile à rater.
5. **Ne pas commencer par la validation multiniveau** du document 01 (`validationLevels`). La sensibilité du rôle la prépare, mais elle vient après les assignations simples.

## 8. Points à trancher

| # | Question | Position proposée |
|---|---|---|
| 1 | Une activité peut-elle être attribuée automatiquement selon le contrat ou le département (document 01 §4) ? | Plus tard ; d'abord attribution manuelle, mais **sur un contrat** (§3.8). |
| 1 bis | Que devient un droit commun à deux contrats successifs ou en biseau ? | Jamais retiré tant qu'un contrat actif le porte (union des droits, comptage de références par contrat, §3.8). |
| 2 | Une identité peut-elle recevoir un rôle hors activité (`DIRECT`) ? | Oui, exceptionnel, avec motif obligatoire. |
| 3 | Le compte de connexion à la console est-il un compte créé par ARC ? | Oui ; le type de compte exigé suit le niveau d'ARC (§5) et jamais un rôle TIER0 sur un compte `standard`. |
| 4 | Un type de compte manquant est-il créé automatiquement ? | Oui : une assignation validée provisionne le compte requis (§3.7), retiré avec la dernière assignation qui l'exige. |
| 4 bis | ARC est-il plafonné (TIER1) ou délègue-t-il le TIER0 à un agent dédié ? | À décider par déploiement (§5) ; le modèle supporte les deux. |
| 5 | Un rôle peut-il couvrir plusieurs annuaires (AD et OpenLDAP) ? | Oui, chaque entitlement porte son système cible. |
| 6 | Qui valide l'ajout d'un entitlement à un rôle quand il appartient à un autre produit ? | Plus tard (validation multiniveau) : le propriétaire du produit concerné ; au début, droit réservé aux administrateurs d'`person-manager`. |
| 7 | Comment un collaborateur est-il relié à son identité ? | Par la corrélation de son compte de connexion (§5.4) ; un compte non corrélé n'a pas d'espace personnel. |
| 8 | Le responsable d'équipe voit-il les sous-équipes ? | Oui, par héritage de la hiérarchie d'équipes (§5.3) ; à confirmer. |
| 9 | Qui valide quand le demandeur est lui-même le responsable de son équipe ? | Le responsable du parent, à défaut un gestionnaire ; jamais lui-même. |
| 10 | Quelles activités sont demandables ? | Un indicateur `requestable` sur l'activité, fixé par les administrateurs (§5.4). |

## 9. Étapes de mise en œuvre

1. Rôles (ensembles d'entitlements) et activités dans `person-manager`, à partir des entitlements déjà relevés ; `product-manager` ne change pas. **Fait** (`/roles`, `/activities`). Le périmètre du rôle est **déclaré** à la création, non déduit ; les entitlements sont des références libres `(système, nom)`, sans lecture des entitlements relevés (le contrat de `arc.sync.entitlement` ne porte pas de niveau) ; seuls les `ARC_ADMIN` écrivent.
2. Assignations dans `person-manager`, rattachées aux contrats de l'identité (calcul des droits effectifs sur la frise des dates des contrats), ordre `ASSIGNMENT`, ajout et retrait de membre dans les agents. **Fait** : assignations `ACTIVITY` et `DIRECT` (motif obligatoire), comptage de références par `(identité, rôle, type de compte)`, contrats successifs, contigus et en biseau, `GET /persons/{id}/rights`, périmètres autorisés par la configuration `arc.rights.scopes`.
3. Console : fiche identité avec carte **Droits** (assignations, dates, retrait, droits effectifs en attente / actifs / échus, création depuis une activité ou un rôle direct) ; onglets **Rôles** et **Activités**, écriture réservée aux `ARC_ADMIN`. **Fait.**
4. Produit « ARC » et ses trois rôles ; vérification de la connexion avec un compte provisionné.
5. Assignations applicatives dans `product-manager`.
6. Délégation fine par manager, puis validation multiniveau. **Responsable de produits (`ARC_OWNER`) : fait** (§5.1) ; périmètre d'identités à trancher (§5.2).
7. Équipes (modèle et appartenances **implémentés** ; groupes `arc-manager-<équipe>` et claim `teams` restent à faire), puis **demandes de droits** (`/me/*`, `/requests/*`, statuts, pas d'auto-validation), puis rôles `ARC_MANAGER` et `ARC_USER` dans `arc-auth` et l'espace *Mon espace* / *Mes demandes* de la console. **Demandes de droits, validation multiniveau et écarts traitables : implémentés** (§5.5) ; cloisonnement par groupes `arc-manager-<équipe>` et claim `teams` : à faire (§5.3).

## 10. Limites connues de la première version

- L'évolution d'un rôle (ajout ou retrait d'entitlements) n'est pas propagée aux droits déjà produits.
- Un ordre `REMOVE` utilise les entitlements courants du rôle, pas ceux du moment de l'ajout.
- L'ordre entre création de compte et ajout au groupe repose sur l'ordre de soumission (même clé de partition), sans accusé de réception.
- Les appartenances relevées dans l'annuaire sont rapprochées des droits effectifs pour la vue « Écarts », mais ne créent pas d'assignation `DISCOVERED` ; le rapprochement des groupes se fait par nom (document 14).
- Le périmètre d'identités du `ARC_OWNER` reste ouvert (§5.2).
- Quotas (§4.1) : pas de verrou entre vérification et création, non appliqués aux comptes découverts, valeurs par défaut non rétroactives.
- La politique de périmètre ne vérifie que la correspondance niveau / type de compte : un rôle `TIER0` reste assignable par un `ARC_PUBLISHER` ou un `ARC_ADMIN`.
