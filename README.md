# VaudTax : modèle de documentation

Dépôt d'exemple à dupliquer pour documenter un projet de la DGNSI. Il ne contient
que de la documentation : le rendu est assuré par un portail central Astro Starlight,
qui agrège le dossier `docs/` de chaque projet.

> **Exemple non officiel.** La partie métier s'inspire des informations publiques de
> [vd.ch](https://www.vd.ch/etat-droit-finances/impots/impots-pour-les-individus/remplir-ma-declaration-dimpot).
> L'architecture, l'API, la configuration et l'exploitation sont **fictives** : elles
> illustrent le format attendu et ne décrivent pas le système réel.

## Créer la documentation d'un nouveau projet

1. Dupliquer ce dépôt (*Use this template* ou *Fork*).
2. Lister ce qu'il reste à personnaliser :

   ```bash
   grep -rn "À adapter" docs .github
   ```

3. Remplacer le contenu VaudTax par celui du projet, page par page, puis retirer
   les encadrés « À adapter ».
4. Supprimer les pages sans objet : une page absente vaut mieux qu'une page vide.
5. Adapter ce README et `.github/CODEOWNERS`.
6. Faire référencer le dépôt dans le portail de documentation.

## Organisation

| Dossier | Contenu | Public visé |
|---|---|---|
| `docs/index.md` | Page d'accueil du projet (**obligatoire**) | Tous |
| `docs/metier/` | Parcours, règles, glossaire | Métier, analystes |
| `docs/guides/` | Modes d'emploi pas à pas | Développeurs |
| `docs/architecture/` | Vues et décisions (ADR) | Architectes, développeurs |
| `docs/exploitation/` | Déploiement, incidents | Exploitation |
| `docs/reference/` | API, configuration | Développeurs, intégrateurs |
| `docs/diagrams/` | Sources et rendus des diagrammes | |
| `docs/html/` | Pages HTML autonomes | |

Les conventions de rédaction sont dans [Contribuer à la documentation](docs/guides/contribuer.md).

## Ce que le portail doit prendre en charge

Le contenu reste indépendant d'Astro. En contrepartie, le portail doit, à l'import :

- copier `docs/` dans `src/content/docs/<projet>/` ;
- convertir les liens relatifs vers des fichiers `.md` en URL du site ;
- copier `docs/html/` et `docs/diagrams/` dans `public/`, et y faire pointer les liens
  et les images. Les `.drawio.svg` ne doivent **pas** passer par le traitement d'images
  d'Astro : leur source embarquée fait échouer le build (`NoImageMetadata`) ;
- donner un libellé aux dossiers dans le menu (`metier` → « Métier »), sinon leur nom brut
  s'affiche ;
- activer le rendu Mermaid, par exemple avec `astro-mermaid`.
