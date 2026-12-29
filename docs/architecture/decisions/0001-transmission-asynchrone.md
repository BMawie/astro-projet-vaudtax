---
title: "ADR 0001 : Transmission asynchrone"
description: Exemple de décision sur la transmission des déclarations au système fiscal.
sidebar:
  order: 1
---

> **À adapter :** décision **fictive**, à supprimer ou à remplacer.

- **Statut** : acceptée
- **Date** : 2026-01-15
- **Décideurs** : équipe projet, architecture

## Contexte

Les dépôts se concentrent à l'approche des échéances. Une indisponibilité du système
fiscal ne doit pas empêcher une personne de déposer sa déclaration.

## Options envisagées

1. **Transmission synchrone** : simple, mais une panne du système fiscal bloque le dépôt.
2. **Transmission asynchrone** : absorbe les pics et les pannes, mais demande un suivi.

## Décision

Transmission asynchrone. La déclaration est enregistrée et la quittance délivrée,
puis la transmission est effectuée en arrière-plan, avec reprise en cas d'échec.

## Conséquences

- Le dépôt reste possible si le système fiscal est indisponible.
- La transmission doit être idempotente, pour éviter les doublons lors des reprises.
- Les transmissions en attente doivent être surveillées : voir la
  [gestion des incidents](../../exploitation/incidents.md).
