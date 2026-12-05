# 19 — Licence EUPL-1.2 et modèle open source

> Ce document explique le choix de la licence et ce qu'elle implique. **Il ne constitue pas un avis juridique** : l'architecture de licences doit être validée par un avocat spécialisé en propriété intellectuelle avant toute publication, surtout si des composants sous des licences différentes sont mélangés.

## 1. Ce que l'EUPL-1.2 permet

Avec l'EUPL-1.2, le projet peut :

- publier le code d'Arckit en open source ;
- autoriser son utilisation commerciale ;
- permettre sa modification et sa redistribution ;
- accepter des contributions externes ;
- vendre de l'hébergement, du support, de l'intégration et des services ;
- exploiter le logiciel sous forme de SaaS.

L'EUPL est une licence **copyleft modérée** : les copies et œuvres dérivées distribuées à des tiers doivent généralement rester sous EUPL, avec publication du code source correspondant. Elle est aussi conçue pour cohabiter avec plusieurs autres licences libres (GPL, AGPL, LGPL, MPL, CeCILL, etc.) : la liste officielle de compatibilité est publiée par la Commission européenne (*Interoperable Europe*, matrice des licences compatibles avec l'EUPL).

## 2. Le point important pour le SaaS

L'EUPL-1.2 traite la **mise à disposition en ligne** et l'accès aux fonctionnalités essentielles du logiciel comme une forme de communication au public. Un tiers ne peut donc pas nécessairement reprendre le code d'Arckit, le modifier et exploiter une version dérivée en ligne en gardant ses modifications secrètes. C'est un avantage par rapport aux licences qui ne déclenchent leurs obligations qu'en cas de redistribution classique.

En pratique, cela protège contre le scénario suivant : une entreprise reprend le moteur open source, l'améliore, le propose comme service concurrent et ne restitue aucune amélioration.

## 3. EUPL ou AGPL ?

| Critère | EUPL-1.2 | AGPLv3 |
|---|---|---|
| Ancrage européen | Très fort | Licence internationale |
| Usage par les administrations | Favorable | Possible, moins spécifiquement européenne |
| SaaS couvert | Oui | Oui |
| Compatibilité avec d'autres licences | Bonne, liste de compatibilité officielle | Plus restrictive |
| Image | Souveraineté et interopérabilité | Copyleft réseau plus connu |
| Risque de friction juridique | Modéré | Modéré à élevé selon les dépendances |

## 4. Choix retenu

**EUPL-1.2 pour le cœur open source**, avec :

- un fichier `LICENSE` officiel dans chaque dépôt (c'est le cas) et la conformité REUSE (`REUSE.toml`, en-têtes SPDX) ;
- les règles de contribution (`CONTRIBUTING.md`) ;
- un inventaire des dépendances et de leurs licences, à tenir à jour (SBOM) ;
- une politique de sécurité (`SECURITY.md`) ;
- un nom et un logo **gérés séparément** du code : la licence du code ne donne aucun droit sur eux ;
- un modèle économique fondé sur le service : hébergement, intégration, gouvernance, rapports et support.

## 5. Séparer réellement les composants

Si certains composants devaient être distribués sous une autre licence que l'EUPL, la séparation doit être **réelle** : dépôts distincts, contrats clairs, interfaces documentées et analyse des dépendances. Le simple fait d'appeler un module non EUPL depuis un module EUPL ne règle pas automatiquement les questions de licence.

À ce jour, tous les composants décrits dans ce dossier (agents, `arc-publisher`, `arc-consolidator` (déprécié), `arc-auth`, `product-manager`, `identity-manager`, `arc-console`) sont publiés sous EUPL-1.2.

## 6. Points de vigilance

- Vérifier la compatibilité de chaque nouvelle dépendance avec l'EUPL-1.2 avant de l'ajouter.
- Exiger des contributeurs qu'ils aient le droit de publier leur contribution sous EUPL-1.2 (le `CONTRIBUTING.md` renvoie à la licence ; une clause ou un DCO signé peut être ajouté).
- Conserver les mentions de copyright et les en-têtes SPDX.
- Faire valider par un avocat toute évolution du modèle (nouvelle licence, composant fermé, double licence).
