---
title: Vue d'ensemble
description: Contexte, composants et flux principaux du système.
sidebar:
  order: 1
---

> **À adapter :** architecture **fictive**. Remplacer les schémas et les tableaux par
> ceux du projet.

## Composants

![Le navigateur appelle le portail web, qui appelle l'API. L'API utilise une base de données, un stockage de documents et le système fiscal.](../diagrams/composants.drawio.svg)

| Composant | Responsabilité |
|---|---|
| **Portail web** | Saisie, contrôles de forme, affichage |
| **API déclaration** | Règles métier, calcul, dépôt |
| **Base de données** | Brouillons et déclarations déposées |
| **Stockage de documents** | Pièces justificatives |
| **Système fiscal** | Traitement des déclarations (système externe) |

## Dépôt d'une déclaration

![Séquence de dépôt : contrôle des règles, enregistrement, réponse avec quittance, puis transmission asynchrone au système fiscal.](../diagrams/depot-declaration.svg)

Source : [`depot-declaration.puml`](../diagrams/depot-declaration.puml)

Le dépôt applique les règles RM-03 et RM-04 du [parcours de déclaration](../metier/parcours.md).
La transmission est asynchrone : voir l'[ADR 0001](./decisions/0001-transmission-asynchrone.md).

## Exigences de qualité

| Exigence | Cible (exemple) | Mise en œuvre |
|---|---|---|
| Disponibilité | *À compléter* | Plusieurs instances sans état |
| Confidentialité | Données fiscales protégées | Chiffrement en transit et au repos |
| Traçabilité | Chaque dépôt est journalisé | Journal d'audit, sans montant ni donnée personnelle |
| Accessibilité | *À compléter* | Tests automatisés et audit manuel |
