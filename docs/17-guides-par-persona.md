# 17 — Guides par profil

> **Statut : rédigé, repris dans la console** (espace **Aide → Guides**, `arc-console/public/guides.js`). Ce document est la référence ; la console en reprend le contenu sous forme de parcours cliquables. Il s'appuie sur les documents 13 (authentification), 14 (comptes et console) et 15 (droits, activités, rôles).

## 1. Profils couverts

Un profil correspond à un **rôle du jeton** émis par `arc-auth`. Un utilisateur peut en cumuler plusieurs : il dispose alors de l'union de leurs droits.

| Profil | Rôle du jeton | Périmètre | Écriture |
|---|---|---|---|
| Administrateur | `ARC_ADMIN` | Tout | Tout, y compris rôles et activités |
| Gestionnaire | `ARC_PUBLISHER` | Tout | Produits, comptes, personnes, contrats, assignations ; **pas** les rôles ni les activités |
| Responsable de produits | `ARC_OWNER` | Ses produits (claim `products`) | Ses produits, leurs profils et leurs comptes applicatifs |
| Lecture seule (audit) | `ARC_READER` | Tout | Aucune |
| Responsable d'équipe | `ARC_MANAGER` | Les personnes de ses équipes | Demandes de droits pour ses membres (rôles et activités), validation, traitement de leurs écarts |
| Collaborateur | `ARC_USER` | Ses propres informations | Demandes de droits (rôles et activités), avec choix du contrat concerné |

Les demandes de droits, leur validation et le traitement des écarts sont implémentés (document 15, §5.5) ; le jeton ne porte pas encore de rôle `ARC_MANAGER` ni de claim `teams` : `person-manager` reconnaît l'appelant et ses personnes par `GET /me`. Le modèle d'équipe est disponible (*Organisation → Équipes*, administrateurs en écriture).

Le profil « Valideur de rôle » (niveaux L1 à L3) de la spécification fonctionnelle (document 01, §8.1) n'a pas de guide propre : la validation est portée par le responsable d'équipe, le gestionnaire et l'administrateur. Le périmètre d'identités est désormais le périmètre d'équipe (document 15, §5.2).

> La console masque les actions selon le rôle, mais **les API restent seules juges des droits** : un `403` fait foi.

## 2. Administrateur (`ARC_ADMIN`)

Il pilote la plateforme : il définit le catalogue de droits et dispose de toutes les actions.

### Ce qu'il peut faire

- Créer et modifier produits, profils, comptes applicatifs et comptes utilisateurs.
- Créer et modifier les personnes, leurs contrats et leurs assignations.
- Créer, modifier et supprimer les rôles et les activités (seul profil à le pouvoir).
- Rejouer la corrélation des comptes non corrélés.
- Consulter les annuaires cibles et choisir celui d'un profil.
- Créer les équipes, les rattacher entre elles et désigner leurs responsables et leurs membres.

### Parcours

**Construire le catalogue de droits**

1. Créer le produit et ses profils. Un profil est un groupe d'annuaire (un entitlement) créé avec son périmètre, de TIER0 (infrastructure d'identité) à TIER2 (postes et utilisateurs).
2. Créer un **rôle** : un nom, un périmètre et la liste des entitlements qu'il délivre (ajoutés dans une fenêtre dédiée, avec des suggestions tirées des rôles existants).
3. Créer une **activité** : une fonction métier qui regroupe des rôles, chacun avec le type de compte sur lequel il est délivré.

**Accueillir un collaborateur**

1. Créer la personne. Le matricule (`I` suivi de six chiffres) est généré, il ne se saisit pas.
2. Ouvrir la fiche et ajouter un contrat : **référence** (obligatoire, fournie par la source RH ou achats), source facultative, type, début (obligatoire), fin. Les droits suivent les contrats : à la fin du contrat, ses droits sont retirés. Deux contrats du même type ne peuvent pas se chevaucher.
   - **Prolonger ou raccourcir** : bouton « Modifier » du contrat (la référence et la source ne changent pas). Un nouveau contrat reçoit une nouvelle référence.
3. Dans la fiche, déplier « Nouvelle assignation » : choisir le contrat puis une activité. Assigner un rôle directement reste une exception, le motif est alors obligatoire.
4. Si le droit exige un type de compte que la personne n'a pas (par exemple `admin`), le compte est créé automatiquement avant l'ajout aux groupes (document 15, §3, point 7).

**Gérer un départ ou un changement**

1. Fixer la date de fin du contrat ou de l'assignation : le retrait est émis le lendemain de la date de fin, le compte reste actif toute la journée.
2. Tant que l'ordre est en attente, le bouton « Dates » permet de changer les dates ou d'annuler. Un ordre déjà exécuté ne s'annule plus.
3. Retirer une activité ne révoque jamais un droit encore justifié par une autre activité ou un autre contrat.

**Cibler plusieurs annuaires**

1. Ouvrir *Configuration → Annuaires* : la liste des cibles (Active Directory, OpenLDAP, SCIM...) est définie par la configuration du déploiement ; l'une est l'annuaire par défaut (document 14, « Annuaires cibles multiples »).
2. À la création d'un profil, choisir l'annuaire où le groupe sera provisionné (le choix n'apparaît que s'il en existe plusieurs).
3. Un type de compte désigne lui aussi un annuaire, visible dans la colonne « Annuaire » de la page Types. Pour une même personne dans deux annuaires, définir deux types de compte.

**Organiser les équipes**

1. Ouvrir *Organisation → Équipes* et créer une équipe (nom, description, équipe de rattachement facultative).
2. Dans sa fiche, ajouter les responsables puis les membres, choisis parmi les personnes. Une équipe qui a des sous-équipes ne peut pas être supprimée.
3. La fiche d'une personne liste désormais ses équipes.

**Fixer les quotas**

1. Ouvrir *Produits → Quotas* : sous « Valeurs par défaut », définir les limites copiées dans chaque nouveau produit (les produits existants ne changent pas).
2. Pour un produit, ouvrir le *Catalogue* et cliquer sur « Quotas » sur sa ligne, puis « Fixer un quota » : cela pose ou remplace une limite (comptes par type et annuaire, ou groupes de sécurité par annuaire). Un critère « Tous » élargit la règle ; la règle la plus fine l'emporte. Sans règle, aucune limite.
3. Quand un quota est atteint, plus personne ne peut créer de compte ni de groupe, administrateur compris. Valider ou refuser les demandes d'augmentation des responsables, ou relever la limite directement (document 15, § 4.1).

**Surveiller**

1. Depuis l'accueil, suivre les volumes et le lien des comptes non corrélés.
2. Après la création d'un produit ou d'une personne, rejouer la corrélation pour rattacher les comptes découverts.

### Bon à savoir

- Un rôle TIER0 ne se délivre que sur un compte `admin` ; un compte `standard` ne reçoit jamais de droit d'administration.
- Le groupe `arc-admins` d'amorçage reste géré à la main dans l'annuaire : c'est le compte de secours si le droit d'administration était perdu (document 15, §5).

## 3. Gestionnaire (`ARC_PUBLISHER`)

Il gère le quotidien. Les rôles et les activités lui sont visibles en lecture seule.

### Ce qu'il peut faire

- Créer, modifier et supprimer produits, profils et comptes applicatifs.
- Gérer les personnes, leurs comptes utilisateurs, leurs contrats et leurs assignations.
- Rejouer la corrélation des comptes.
- Consulter les rôles, les activités et les types.

### Parcours

**Rattacher une application**

1. Créer le produit, puis ses profils avec leur périmètre.
2. Créer les comptes applicatifs en choisissant le produit et le type de compte ; les métadonnées demandées dépendent du type.
3. Poser au besoin une date de début ou de fin : l'ordre est planifié et reste annulable tant qu'il est en attente.

**Donner des droits à une personne**

1. Ouvrir la fiche de la personne.
2. Vérifier qu'un contrat actif existe, sinon l'ajouter : les droits sont portés par le contrat.
3. Créer l'assignation à partir d'une activité existante. S'il manque une activité ou un rôle, le demander à un administrateur.

**Traiter les comptes non corrélés**

1. Filtrer la liste sur « Non corrélés » : ces comptes ont été découverts dans l'annuaire sans produit ni personne correspondants.
2. Créer le produit ou la personne manquante, puis lancer « Rejouer la corrélation ».

### Bon à savoir

- Les boutons de création de rôle et d'activité n'apparaissent pas.
- Supprimer une entité dont la création est encore en attente annule l'ordre ; si elle est active, un ordre de suppression immédiat est émis (document 14, §3).

## 4. Responsable de produits (`ARC_OWNER`)

Il répond d'un ou plusieurs produits et ne voit que ceux-là (document 15, §5.1). L'accès à `person-manager` lui est refusé.

### Ce qu'il peut faire

- Consulter et modifier ses produits, leurs profils et leurs comptes applicatifs.
- Créer un compte applicatif sur l'un de ses produits (le produit se choisit dans une liste fermée), dans la limite des quotas du produit.
- Poser des dates de début et de fin, et annuler un ordre en attente.

### Parcours

**Gérer ses produits**

1. Ouvrir le catalogue : seuls ses produits apparaissent.
2. Ajouter ou retirer des profils (groupes d'annuaire) de son produit, avec leur périmètre.

**Suivre et augmenter un quota**

1. Ouvrir le *Catalogue* et cliquer sur « Quotas » sur la ligne d'un produit : il affiche l'utilisé sur la limite fixée. La page *Produits → Quotas* liste les informations non lues (quota atteint, création refusée) et les demandes.
2. Quand un quota est atteint, la création de comptes ou de groupes est bloquée. Dans les quotas du produit, cliquer sur « Demander une augmentation », indiquer la limite souhaitée et le motif.
3. L'administrateur valide (éventuellement avec une autre limite) ou refuse ; le responsable en est informé.

**Créer un compte applicatif**

1. Ouvrir les comptes applicatifs et déplier « Nouveau compte ».
2. Choisir l'un de ses produits, le type de compte, et renseigner les métadonnées.
3. Le compte est créé et un ordre de provisioning est émis. Une date de début le planifie ; une date de fin programme sa suppression.

### Bon à savoir

- Le périmètre vient du jeton : il suit l'appartenance aux groupes d'annuaire `arc-owner-<produit>`. Pour l'étendre, demander à un administrateur.
- Un produit hors périmètre est introuvable (`404`) : son existence n'est pas révélée.
- Créer ou supprimer un produit et rejouer la corrélation globale sont réservés au gestionnaire (`403`).
- Cumulé avec la lecture seule, le responsable voit tout le catalogue mais ne modifie que ses produits.

## 5. Lecture seule — audit (`ARC_READER`)

Il consulte tout sans rien modifier : c'est le profil d'audit et de conformité. Aucun bouton d'action ne s'affiche.

### Ce qu'il peut faire

- Parcourir les produits, les comptes, les personnes, les rôles, les activités et les types.
- Lire la fiche d'une personne : contrats, comptes, assignations et droits effectifs.
- Filtrer les comptes, notamment les non corrélés.

### Parcours

**Contrôler les droits d'une personne**

1. Rechercher la personne (matricule, nom ou e-mail) puis ouvrir sa fiche.
2. Lire les droits effectifs : en attente (début futur), actifs ou échus (date de fin dépassée), calculés sur tous les contrats.
3. Lire le tableau des assignations : activité ou rôle direct. Une assignation directe est une exception et porte un motif.

**Repérer les écarts**

1. Filtrer les comptes utilisateurs sur « Non corrélés » : ils existent dans l'annuaire sans personne connue.
2. Faire de même pour les comptes applicatifs sans produit.
3. Relire les rôles et leur périmètre : un rôle TIER0 ne doit se délivrer que sur un compte `admin`.
4. Dans *Habilitations → Écarts*, traiter une appartenance non justifiée : la retirer du groupe, l'accepter en exception (motif obligatoire) ou la régulariser par une demande de droit qui la justifie (document 15, §5.5).

### Bon à savoir

- Les badges ne reposent jamais sur la couleur seule : le libellé (actif, expiré, création le…) porte le sens.
- Les comptes de démonstration ont des mots de passe publics (document 13, §6) : ils ne doivent pas servir hors démonstration.

## 6. Responsable d'équipe (`ARC_MANAGER`)

> Implémenté pour les demandes et les écarts (document 15, §5.5) ; le jeton ne porte pas encore de claim `teams`.

Il répond d'une équipe ou d'une organisation, voit les collaborateurs qui en font partie et valide leurs demandes de droits.

### Ce qu'il peut faire

- Consulter les personnes de ses équipes : contrats, comptes, assignations et droits effectifs.
- Assigner une activité à un membre de son équipe, avec des dates facultatives.
- Valider ou refuser les demandes de ses collaborateurs, avec un motif.
- Suivre ce que son équipe détient et ce qui arrive à échéance.

### Parcours

**Retrouver son équipe**

1. Ouvrir *Équipes* : ses équipes et leurs membres apparaissent, les autres ne sont pas visibles.
2. Ouvrir la fiche d'un membre pour lire ses contrats, ses comptes et ses droits effectifs.

**Valider une demande**

1. Ouvrir la liste des demandes en attente : demandeur, activité, motif et dates souhaitées.
2. Vérifier que l'activité correspond à la fonction de la personne et que les dates restent dans son contrat.
3. Valider ou refuser en indiquant un motif. La validation crée l'assignation et planifie les ordres ; le refus est tracé.

**Donner des droits à un collaborateur**

1. Ouvrir la fiche du membre, puis « Nouvelle assignation » : choisir le contrat et une activité du catalogue.
2. Les rôles sensibles (périmètre TIER0, validation à plusieurs niveaux) ne s'assignent pas seul : la demande remonte à un gestionnaire ou à un administrateur.

### Bon à savoir

- Le périmètre vient du jeton : il suit l'appartenance aux groupes d'annuaire `arc-manager-<équipe>`.
- Un responsable ne valide jamais sa propre demande.
- Créer ou modifier une activité ou un rôle reste réservé aux administrateurs ; créer une personne ou un contrat, aux gestionnaires.

## 7. Collaborateur (`ARC_USER`)

> Implémenté (document 15, §5.5) : demandes de rôles et d'activités, avec choix du contrat.

Il accède à ses propres informations, et seulement à elles, et peut demander des droits soumis à validation.

### Ce qu'il peut faire

- Consulter sa fiche, ses contrats et ses comptes.
- Lire ses droits : en attente, actifs ou échus.
- Demander une activité du catalogue, avec un motif et des dates facultatives.
- Suivre ses demandes et annuler celles qui sont en attente.

### Parcours

**Voir ce qu'il détient**

1. Ouvrir *Mon espace* : comptes, contrats et droits effectifs réunis sur une page.
2. Un droit est « en attente » avant sa date de début, « actif » ensuite, « échu » après sa date de fin ou celle du contrat.

**Demander des droits**

1. Dans *Mes demandes*, choisir « Nouvelle demande » puis une activité du catalogue (seules les activités ouvertes à la demande sont proposées).
2. Renseigner le motif et, si besoin, les dates souhaitées, bornées par le contrat.
3. Envoyer : la demande passe au responsable d'équipe, puis à un niveau supérieur si un rôle est sensible.
4. Suivre l'état (en attente, validée, refusée, annulée). Une demande validée devient une assignation.

**Retirer ou corriger une demande**

1. Tant qu'elle est en attente, l'annuler. Une fois validée, c'est l'assignation qu'il faut faire retirer par son responsable.

### Bon à savoir

- Il ne voit jamais les droits ni les comptes d'une autre personne.
- Il demande des activités, pas des rôles : un rôle direct est une exception réservée à un gestionnaire.
- Si l'activité exige un type de compte qu'il n'a pas, le compte est créé une fois la demande validée.
- Il ne peut pas valider sa propre demande.

## 8. Vocabulaire

| Terme | Définition |
|---|---|
| Identité | Ce qui possède des comptes et reçoit des droits. Elle est soit une personne, soit un produit. |
| Personne | Une identité humaine, identifiée par son matricule. Employé, prestataire ou stagiaire : c'est son contrat qui porte le statut juridique. |
| Produit | Une identité applicative : une application ou un service, avec ses profils et ses comptes applicatifs. |
| Contrat | Lien juridique d'une personne avec l'organisation, pour une période (employé, prestataire, stagiaire). Les droits suivent les contrats. |
| Compte | Identifiant d'annuaire d'une identité : utilisateur (`standard`, `admin`) pour une personne, applicatif (non utilisateur) pour un produit. |
| Profil (entitlement) | Un groupe d'un annuaire cible, avec un périmètre. |
| Rôle | Un ensemble d'entitlements, éventuellement de plusieurs produits. |
| Activité | Une fonction métier : des rôles, chacun sur un type de compte. |
| Assignation | Une identité reçoit une activité ou un rôle, avec des dates facultatives. Pour une personne, elle est rattachée à un contrat. |
| Périmètre | TIER0 (infrastructure d'identité), TIER1 (serveurs et applications), TIER2 (postes et utilisateurs). |
| Ordre | Instruction de provisioning émise à la création, à la fin ou à la suppression ; annulable tant qu'elle est en attente. |
| Équipe | Regroupement de personnes avec des responsables, pouvant dépendre d'une autre équipe. Gérée par les administrateurs ; le cloisonnement des responsables par équipe n'est pas encore disponible. |
| Annuaire cible | Le système (Active Directory, OpenLDAP, SCIM...) qui reçoit les ordres de provisioning. Un profil ou un type de compte en désigne un, sinon l'annuaire par défaut est utilisé. |
| Demande de droits | Requête pour obtenir un rôle ou une activité, portée par un contrat, validée par un ou plusieurs niveaux avant de devenir une assignation. Un collaborateur la fait pour lui-même, un responsable pour ses membres. |

## 9. Maintenance

Les guides de la console sont écrits à la main dans `arc-console/public/guides.js` ; ils ne sont pas générés depuis ce document. Toute évolution de droits (nouveau profil, nouvelle action, nouvel espace) se reporte **dans les deux** : ce document, puis `guides.js`. Les libellés de boutons cités doivent rester ceux de l'interface.
