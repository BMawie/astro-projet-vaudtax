---
title: Contribuer à la documentation
description: Conventions de rédaction, de diagrammes et de relecture.
sidebar:
  order: 2
---

Cette page est commune à tous les projets : conservez-la telle quelle.

## Règles pour chaque page

Chaque fichier Markdown commence par un en-tête. `title` est obligatoire :

```yaml
---
title: Titre de la page
description: Une phrase qui résume le contenu.
sidebar:
  order: 1
---
```

- **Titres** : commencer à `##`. Le titre principal vient de `title`.
- **Noms de fichiers** : minuscules, sans accent ni espace, avec des tirets (`vue-ensemble.md`).
- **Liens internes** : relatifs et avec l'extension, par exemple `[API](../reference/api.md)`.
  Ils fonctionnent ainsi sur GitHub, et le portail les convertit.
- **Format** : `.md` uniquement. Pas de `.mdx`, qui lierait le contenu au portail.
- **Encadrés** : utiliser une citation (`>`), lisible sur GitHub comme sur le portail.
- **Images** : toujours avec un texte alternatif utile.

## Diagrammes

| Besoin | Format | Où |
|---|---|---|
| Flux ou séquence simple | Mermaid | Directement dans la page |
| Séquence ou UML détaillé | PlantUML | `diagrams/nom.puml` et son rendu `nom.svg` |
| Schéma libre, architecture | draw.io | `diagrams/nom.drawio.svg` |

**PlantUML** : après chaque modification, régénérer le SVG et committer les deux fichiers.

```bash
java -jar plantuml.jar -tsvg docs/diagrams/*.puml
```

N'utilisez pas de serveur PlantUML public pour un schéma interne : son contenu y serait transmis.

**draw.io** : ouvrir le fichier `.drawio.svg` dans draw.io, modifier, enregistrer. Le
même fichier sert de source et d'image, sans export.

## Pages HTML

Déposer dans `docs/html/` les pages autonomes, comme un rapport généré. Elles sont
publiées telles quelles : sans le menu du portail, et hors de sa recherche.
Pour du contenu rédigé, préférer le Markdown.

## Avant de publier

- [ ] Aucun secret, donnée personnelle, adresse interne ou détail de sécurité exploitable
- [ ] Les liens et les images s'affichent dans l'aperçu GitHub
- [ ] Les commandes ont été testées
- [ ] La modification est relue par une autre personne, via une pull request

La documentation se met à jour dans la même pull request que le changement qu'elle décrit.
