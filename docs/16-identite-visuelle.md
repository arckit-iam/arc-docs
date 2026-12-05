# 16 — Identité visuelle d'Arckit

> **Statut : direction artistique retenue, dessin à finaliser.** Ce document fixe le concept, la palette, la signature et les règles d'usage. Le symbole est un **∅ dessiné** (cercle et diagonale), déjà appliqué à la console web (`arc-console`) ; son dessin définitif (proportions, angles, coupure éventuelle du cercle) reste à produire par un graphiste (voir le brief en section 9). L'esquisse de la section 2 illustre la construction retenue.

## 1. Concept : l'ensemble vide ∅

Le symbole s'inspire de l'**ensemble vide** mathématique ∅ : un cercle traversé par une diagonale. Il exprime l'objectif produit : **réduire l'ensemble des vulnérabilités détectées à ∅**.

Le signe doit être :

- géométrique et minimaliste, reconnaissable à 16 px comme en grand format ;
- propriétaire : on n'utilise pas le caractère Unicode ∅, on dessine un signe original ;
- distinct des codes génériques de la cybersécurité. **À éviter** : cadenas, clés, boucliers, serrures, circuits imprimés.

## 2. Construction : le ∅ dessiné

Le logo est un **∅ géométrique** : un cercle et une diagonale unique, de même épaisseur de trait, qui dépasse légèrement du cercle de part et d'autre. Il évoque à la fois :

- **l'absence** de failles (l'ensemble vide) ;
- **l'accès** contrôlé : une barre qui traverse le cercle, comme un point de passage ;
- **l'architecture** : un tracé construit, rigoureux, sans ornement.

Principe de construction (esquisse, non définitive) :

- cercle centré, de rayon égal à environ 22 % de la largeur de la tuile ;
- diagonale de bas-gauche à haut-droite (sens conventionnel du ∅), à 45°, centrée sur le cercle et qui le dépasse d'environ les deux tiers de son rayon ;
- traits à bouts arrondis, épaisseur identique pour le cercle et la diagonale ;
- épaisseur augmentée pour la variante favicon (lisibilité à 16 px) ;
- version « tuile » : symbole cyan sur carré arrondi bleu nuit.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 128 128" width="160" height="160" fill="none" stroke="#19C3D1" stroke-width="9" stroke-linecap="round" stroke-linejoin="round">
  <rect width="128" height="128" rx="28" fill="#0B1F33" stroke="none"/>
  <circle cx="64" cy="64" r="28"/>
  <path d="M30 98 L98 30"/>
</svg>
```

Le fichier utilisé par la console est `public/logo.svg` du dépôt `arc-console` (et `favicon.svg` pour la variante à traits épaissis).

### Piste explorée : un ∅ construit avec un « A »

Une variante où la diagonale devient la jambe d'un **A abstrait** (A comme Arckit, architecture, accès, authentification) a été étudiée. Elle n'est pas retenue pour l'instant : à petite taille, le A complique le signe et le fait ressembler à un A dans un cercle plutôt qu'à un ensemble vide, ce qui affaiblit l'idée centrale. Elle reste une évolution possible si le dessin final du ∅ paraît trop proche du symbole mathématique générique.

## 3. Palette de couleurs

Palette sobre, orientée confiance.

| Rôle | Nom | Hex | Usage |
|---|---|---|---|
| Principale | **Bleu nuit** | `#0B1F33` | Nom **ARCKIT**, textes, fonds sombres : sécurité, sérieux, infrastructure |
| Accent | **Cyan électrique** | `#19C3D1` | Symbole ∅ : technologie, identité numérique, modernité |
| Fond | **Blanc cassé** | `#F5F7FA` | Fonds clairs, lisibilité et clarté |
| Statut (option) | **Vert sécurité** | `#35C98A` | État sain, conformité, absence d'alerte |

Règles :

- le cyan (ou le vert) est réservé au **symbole ∅** ; le nom **ARCKIT** reste en bleu nuit (ou en blanc cassé sur fond sombre) ;
- le vert sécurité sert aussi d'indicateur d'état (« aucun écart détecté ») dans les rapports et la console, jamais comme couleur de marque principale ;
- les statuts d'alerte (avertissement, critique) ne font pas partie de la marque : ils seront définis avec la charte de la console (document 14).

### Contraste et accessibilité

Rapports de contraste calculés (WCAG 2.x), valeurs arrondies à vérifier avec un outil dédié avant validation :

| Texte / élément | Fond | Ratio | Verdict |
|---|---|---|---|
| Bleu nuit `#0B1F33` | Blanc cassé `#F5F7FA` | ≈ 15,5 : 1 | Conforme AAA |
| Blanc cassé `#F5F7FA` | Bleu nuit `#0B1F33` | ≈ 15,5 : 1 | Conforme AAA |
| Cyan `#19C3D1` | Bleu nuit `#0B1F33` | ≈ 7,8 : 1 | Conforme AAA |
| Vert `#35C98A` | Bleu nuit `#0B1F33` | ≈ 7,8 : 1 | Conforme AAA |
| Cyan `#19C3D1` | Blanc cassé `#F5F7FA` | ≈ 2,0 : 1 | **Insuffisant** (< 3 : 1 requis pour un graphique) |
| Vert `#35C98A` | Blanc cassé `#F5F7FA` | ≈ 2,0 : 1 | **Insuffisant** |

Conséquences :

- sur **fond sombre**, le symbole cyan s'utilise tel quel ;
- sur **fond clair**, ne pas utiliser le cyan ou le vert pour du texte ni pour un signe porteur de sens seul. Utiliser le symbole en bleu nuit (version monochrome) ou une variante cyan assombrie, par exemple `#0E8A96` (≈ 3,8 : 1 sur blanc cassé, à valider) ;
- ne jamais transmettre un état par la seule couleur (vert / rouge) : ajouter un libellé ou une icône.

## 4. Signature et slogans

### Signature retenue

> **Arckit — Identités maîtrisées. Accès sécurisés.**

Claire pour tous les publics, elle est utilisée par défaut (site, présentations, signature d'e-mail, pied de page des documents).

### Slogans alternatifs

| Slogan | Cible / usage |
|---|---|
| Arckit — Réduire l'ensemble des failles détectables à ∅. | Supports commerciaux, rapports (RSSI, spécialistes IAM) |
| Arckit — Pour tendre vers un ensemble de vulnérabilités détectées égal à ∅. | Rapports, livres blancs |
| Arckit — Construire la confiance numérique. | Corporate, recrutement |
| Arckit — Secure identities. Empty attack surface. | International, anglophone |
| Arckit — Zero gaps in identity security. | International, anglophone |

Le slogan mathématique est original et mémorable auprès des RSSI et des spécialistes IAM, mais il demande parfois une explication. On le réserve aux supports commerciaux et aux rapports ; la signature par défaut reste « Identités maîtrisées. Accès sécurisés. ».

### Version anglaise de la signature

> **Arckit — Controlled identities. Secured access.**

### Formulations à ne pas utiliser

Dire que « l'ensemble des failles est vide » est une promesse absolue qu'aucun éditeur ne peut tenir. À proscrire : « zéro faille », « 100 % sécurisé », « inviolable », et toute formule affirmant l'absence de vulnérabilités sans qualificatif.

Privilégier des termes mesurables :

- failles **détectées** ;
- vulnérabilités **connues** ;
- écarts de configuration **identifiés** ;
- risques **résiduels maîtrisés**.

Exemples acceptables :

- « Réduire l'ensemble des failles détectables à ∅. »
- « Pour tendre vers un ensemble de vulnérabilités détectées égal à ∅. »

Cette cohérence est aussi un argument de crédibilité : le positionnement d'Arckit repose sur la détection et la traçabilité (documents 04 et 06), pas sur une garantie d'invulnérabilité.

## 5. Typographie

Les polices ne sont pas arrêtées. Critères de choix :

- **Nom ARCKIT** : sans-serif géométrique, capitales, interlettrage légèrement augmenté, graisse medium ou semi-bold ;
- **Textes courants** : sans-serif neutre et très lisible à petite taille, avec chiffres tabulaires pour les rapports et tableaux ;
- **Code, identifiants, DN, SID** : police à chasse fixe ;
- polices sous licence libre (par exemple SIL OFL) pour pouvoir les embarquer dans la documentation, la console et les rapports PDF sans contrainte.

## 6. Déclinaisons du logo

| Version | Description | Usage |
|---|---|---|
| **Principale** | Symbole cyan + **ARCKIT** bleu nuit, sur fond clair ou foncé selon contraste (section 3) | Site, présentations, documents |
| **Horizontale** | Symbole à gauche, nom à droite | En-têtes, signatures d'e-mail |
| **Verticale** | Symbole au-dessus du nom | Couvertures, affiches |
| **Symbole seul** | ∅ dessiné, sans nom | Avatar, favicon, icône d'application |
| **Monochrome** | Une seule couleur (bleu nuit, blanc ou noir) | Impression N&B, tampon, fax, filigrane |
| **Favicon / icône d'app** | Symbole simplifié (traits épaissis, sans détail fin) sur carré arrondi bleu nuit | Onglet navigateur, console web, mobile |
| **Rapports de sécurité** | Version monochrome + bandeau de signature | Pied de page et couverture des rapports générés |

Formats à livrer : **SVG** (référence vectorielle), PNG transparents (16, 32, 48, 64, 128, 256, 512 px), ICO pour le favicon, PDF vectoriel pour l'impression.

### Tailles minimales

- symbole seul : **16 px** à l'écran, **6 mm** à l'impression ;
- logo complet (symbole + nom) : **80 px** de large à l'écran, **25 mm** à l'impression ;
- en dessous de 24 px, utiliser la variante favicon (traits épaissis).

### Zone de protection

Garder autour du logo une marge libre égale à la **largeur du cercle du symbole divisée par 2** (notée *x*) sur les quatre côtés. Aucun texte, image ou bord de page ne doit y entrer.

## 7. Usages interdits

- déformer, étirer, pivoter ou incliner le symbole ;
- recolorer le symbole hors palette ou ajouter ombre, dégradé, relief ou effet lumineux ;
- placer le symbole cyan sur un fond clair (contraste insuffisant, voir section 3) ;
- poser le logo sur une photo chargée ou un fond sans contraste suffisant ;
- séparer ou réarranger le cercle et la diagonale (par exemple la décaler, la raccourcir pour qu'elle reste dans le cercle ou changer son sens) ;
- remplacer le symbole par le caractère Unicode ∅ ;
- ajouter un cadenas, une clé ou un bouclier au logo.

## 8. Ton et positionnement

- **Précis** : on affirme ce qui est mesuré et traçable, rien de plus.
- **Sobre** : style B2B, SaaS, international, haut de gamme ; pas de jargon martial ni de vocabulaire anxiogène.
- **Pédagogique** : le symbole ∅ s'explique en une phrase (« notre objectif : zéro vulnérabilité détectée non traitée »).
- **Bilingue** : toutes les déclinaisons existent en français et en anglais.

### Cohérence avec la documentation

- les diagrammes de ce dépôt (Mermaid) utilisent la palette sans imposer de style, tant que le thème n'est pas défini ;
- les noms de produits internes (`arc-auth`, `arc-publisher`, `product-manager`…) ne changent pas : l'identité visuelle concerne la marque **Arckit**, pas les identifiants techniques.

## 9. Brief pour la création du logo

> Concevoir l'identité visuelle d'**Arckit**, entreprise spécialisée dans la cybersécurité, la gestion des identités et des accès. Le symbole central doit s'inspirer de l'ensemble vide mathématique ∅, afin d'exprimer l'absence de vulnérabilités détectées. Créer un signe géométrique, minimaliste et propriétaire : un cercle traversé par une diagonale unique, dessiné sur mesure (pas le caractère Unicode). Évoquer la confiance numérique, l'architecture, l'authentification, le contrôle des accès et la réduction de la surface d'attaque. Éviter les cadenas, les clés et les boucliers génériques. Explorer, sans l'imposer, une variante où la diagonale forme la jambe d'un « A » abstrait.
>
> Livrables : version couleur, version monochrome, favicon, icône d'application, déclinaisons horizontale et verticale, utilisation dans des rapports de sécurité, charte d'usage (zone de protection, tailles minimales, interdits). Vérifier la lisibilité à 16 px et le contraste sur fonds clair et sombre. Style B2B, SaaS, international, précis et haut de gamme.

**Recommandation finale** : un symbole propriétaire **∅** (cercle et diagonale unique), avec le nom **ARCKIT** en capitales et la signature **« Identités maîtrisées. Accès sécurisés. »**.

## 10. Points à trancher

| Sujet | Question |
|---|---|
| Nom | Vérifier la disponibilité de la marque « Arckit » (INPI, EUIPO, noms de domaine, dépôts de code) avant de produire le logo |
| Licence de la marque | Le dépôt est sous CC-BY-4.0 : le logo, le nom et les slogans **ne sont pas** cédés par cette licence. Préciser dans une politique de marque que seule la documentation est réutilisable, pas l'identité visuelle |
| Coupure du cercle | Cercle fermé ou ouvert (point d'entrée contrôlé) ? |
| Variante « A » | Conserver le ∅ pur ou intégrer le A à la diagonale (section 2) ? |
| Distinction du ∅ générique | Le dessin est-il assez propriétaire pour être déposé comme marque figurative, vu la proximité avec le symbole mathématique ? |
| Variante sur fond clair | Symbole en bleu nuit ou cyan assombri ? |
| Polices | Choix définitif et licence |
| Charte de la console | Couleurs de statut, mode sombre, composants (lien avec le document 14) |
| Slogan principal | Confirmer « Identités maîtrisées. Accès sécurisés. » comme signature par défaut |
