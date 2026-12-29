---
title: Parcours de déclaration
description: Étapes suivies par une personne contribuable, de la reprise des données au dépôt.
sidebar:
  order: 1
---

> **À adapter :** décrire le parcours principal du projet, du point de vue de
> l'utilisateur et sans détail technique.

## Étapes

```mermaid
flowchart TD
    A[Accéder à la prestation] --> B{Données de l'année<br/>précédente ?}
    B -->|Oui| C[Importer le fichier<br/>.tax ou .vaudtax]
    B -->|Non| D[Saisir la déclaration]
    C --> D
    D --> E{Mode simulation ?}
    E -->|Oui| F[Consulter le résultat<br/>sans transmettre]
    E -->|Non| G[Déposer la déclaration]
    G --> H[Transmettre les pièces<br/>justificatives]
    G -.->|Correction dans le délai| D
```

*Schéma simplifié à titre d'exemple.*

## Règles métier

| Réf. | Règle | Source |
|---|---|---|
| RM-01 | Depuis la déclaration 2025, seule la prestation en ligne permet de remplir la déclaration. | [Années antérieures][anterieures] |
| RM-02 | La déclaration précédente peut être reprise depuis un fichier `.tax` (logiciel) ou `.vaudtax` (prestation). | [Aide 2025][aide] |
| RM-03 | Le nombre de dépôts électroniques est limité à 5. | [Aide 2025][aide] |
| RM-04 | Une déclaration déposée est modifiable pendant 6 jours au maximum dès le premier dépôt électronique. | [Aide 2025][aide] |
| RM-05 | Le mode simulation n'entraîne aucune transmission de la déclaration. | [Aide 2025][aide] |

Ces règles concernent la période fiscale 2025 et sont à vérifier à la source avant
toute réutilisation. Leur référence (`RM-xx`) sert à les citer dans les autres pages,
les tickets et les tests.

## Prestations liées

- **e-PJ** : envoi en ligne des pièces justificatives.
- **e-Délai** : prolongation du délai de dépôt.
- **e-PlanRecouvrement** : paiement échelonné.

[anterieures]: https://www.vd.ch/etat-droit-finances/impots/impots-pour-les-individus/remplir-ma-declaration-dimpot/vaudtax-annees-anterieures
[aide]: https://www.vd.ch/etat-droit-finances/impots/impots-pour-les-individus/remplir-ma-declaration-dimpot/prestation-vaudtax/aide-prestation-vaudtax-2025
