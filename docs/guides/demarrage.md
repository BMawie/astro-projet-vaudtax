---
title: Démarrage rapide
description: Installer et lancer le projet sur un poste de développement.
sidebar:
  order: 1
---

> **À adapter :** contenu fictif. Une personne qui découvre le projet doit pouvoir
> suivre cette page sans aide. Faites-la tester à chaque arrivée dans l'équipe.

## Prérequis

- Git
- Docker et Docker Compose
- Un accès au dépôt du code source

## Installation

1. Cloner le code source :

   ```bash
   git clone <url-du-depot>
   cd <nom-du-depot>
   ```

2. Créer la configuration locale :

   ```bash
   cp .env.example .env
   ```

   Les variables sont décrites dans la page [Configuration](../reference/configuration.md).

3. Démarrer les services :

   ```bash
   docker compose up -d
   ```

## Vérification

```bash
curl http://localhost:8080/health
```

Réponse attendue :

```json
{ "status": "UP" }
```

## Problèmes fréquents

| Symptôme | Cause probable | Solution |
|---|---|---|
| `port is already allocated` | Le port 8080 est déjà utilisé | Modifier `APP_PORT` dans `.env` |
| `/health` ne répond pas | La base de données démarre encore | Attendre, puis consulter `docker compose logs` |

N'utilisez jamais de données fiscales réelles sur un poste de développement.
