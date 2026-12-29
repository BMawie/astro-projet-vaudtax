---
title: Configuration
description: Variables d'environnement de l'application.
sidebar:
  order: 2
---

> **À adapter :** variables **fictives**. Ne jamais indiquer la valeur d'un secret,
> seulement son nom et l'endroit où il est géré.

| Variable | Obligatoire | Défaut | Description |
|---|---|---|---|
| `APP_PORT` | Non | `8080` | Port d'écoute |
| `DATABASE_URL` | Oui | | Adresse de la base de données |
| `DATABASE_PASSWORD` | Oui | | **Secret** : fourni par le gestionnaire de secrets |
| `PERIODE_FISCALE` | Oui | | Période fiscale ouverte, par exemple `2025` |
| `DEPOTS_MAX` | Non | `5` | Nombre maximal de dépôts (RM-03) |
| `DELAI_MODIFICATION_JOURS` | Non | `6` | Délai de modification (RM-04) |
| `LOG_LEVEL` | Non | `info` | `debug`, `info`, `warn` ou `error` |

Les règles `RM-xx` sont définies dans le [parcours de déclaration](../metier/parcours.md).
