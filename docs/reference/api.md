---
title: API
description: Points d'entrée, formats et erreurs de l'API de déclaration.
sidebar:
  order: 1
---

> **À adapter :** API **fictive**. Si une spécification OpenAPI existe, y renvoyer
> plutôt que de recopier son contenu.

## Points d'entrée

| Méthode | Chemin | Rôle |
|---|---|---|
| `POST` | `/declarations` | Créer un brouillon |
| `GET` | `/declarations/{id}` | Lire une déclaration |
| `PUT` | `/declarations/{id}` | Modifier un brouillon |
| `POST` | `/declarations/{id}/depot` | Déposer la déclaration |
| `POST` | `/declarations/{id}/justificatifs` | Ajouter une pièce justificative |

## Exemple : déposer une déclaration

```http
POST /declarations/7f3a/depot HTTP/1.1
Authorization: Bearer <jeton>
```

```json
{
  "id": "7f3a",
  "periodeFiscale": 2025,
  "statut": "DEPOSEE",
  "numeroDepot": 1,
  "quittance": "EXEMPLE-0001"
}
```

## Erreurs

| Code HTTP | Code métier | Signification |
|---|---|---|
| `400` | `SAISIE_INVALIDE` | Un contrôle de saisie a échoué |
| `401` | | Jeton absent ou expiré |
| `404` | | Déclaration introuvable |
| `409` | `LIMITE_DEPOTS` | Nombre maximal de dépôts atteint (RM-03) |
| `409` | `DELAI_DEPASSE` | Délai de modification dépassé (RM-04) |

Les règles `RM-xx` sont définies dans le [parcours de déclaration](../metier/parcours.md).
Les contrôles de saisie sont listés dans le [catalogue HTML](../html/controles-saisie.html).
