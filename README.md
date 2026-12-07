# Profil et fichiers communs de FAYAMA.AI · Profile and shared files

Ce dépôt contient le profil public de l'organisation [`fayama-ai`](https://github.com/fayama-ai) et les fichiers que GitHub applique par défaut à tous ses dépôts.

*This repository holds the public profile of the [`fayama-ai`](https://github.com/fayama-ai) organisation and the files GitHub applies by default to all its repositories.*

## Contenu · Contents

| Fichier · File | Rôle · Purpose |
|---|---|
| [`profile/README.md`](profile/README.md) | La présentation affichée à tout le monde sur [github.com/fayama-ai](https://github.com/fayama-ai), en français et en anglais · *The public presentation shown on the organisation page, in French and English* |
| `profile/fayama-logo.png`, `profile/fayama-avatar.png` | Logo et avatar de l'organisation · *Organisation logo and avatar* |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Modèles d'issues : bug, fonctionnalité, demande de données · *Issue forms: bug, feature, data request* |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Modèle de Pull Request · *Pull request template* |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Branches, commits, Pull Requests et règles sur les données · *Branches, commits, pull requests and data rules* |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Code de conduite · *Code of conduct* |
| [`SECURITY.md`](SECURITY.md) | Signaler une vulnérabilité ou une fuite de données, en privé · *Reporting a vulnerability or a data leak, privately* |
| [`SUPPORT.md`](SUPPORT.md) | Où poser une question · *Where to ask for help* |
| [`workflow-templates/`](workflow-templates) | Modèle de CI Python (ruff et pytest), proposé dans l'onglet *Actions* des dépôts qui ont un `pyproject.toml` · *Python CI starter (ruff and pytest), offered in the Actions tab of repositories with a `pyproject.toml`* |

## Comment GitHub les utilise · How GitHub uses them

- **Profil · Profile.** GitHub affiche `profile/README.md` à tout le monde sur la page de l'organisation. Les membres connectés voient en plus une page d'accueil interne, qui vient d'un dépôt privé. · *GitHub shows `profile/README.md` to everyone on the organisation page. Signed-in members also see an internal home page, from a private repository.*
- **Fichiers par défaut · Default files.** Un dépôt de l'organisation qui n'a pas son propre `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `SUPPORT.md`, modèle d'issue ou de Pull Request utilise ceux d'ici. Un fichier du même nom dans le dépôt l'emporte. · *A repository without its own copy of these files uses the ones here. A file of the same name in the repository takes precedence.*
- **Modèles de workflow · Workflow templates.** Les fichiers de `workflow-templates/` apparaissent dans *Actions > New workflow* pour les dépôts de l'organisation. · *They appear under Actions > New workflow for the organisation's repositories.*

## Modifier · Making changes

Ce dépôt est public : tout ce qui y entre est visible de tous. · *This repository is public: everything in it is visible to anyone.*

1. Créez une branche et ouvrez une Pull Request, comme le décrit [`CONTRIBUTING.md`](CONTRIBUTING.md). Pas de poussée directe sur `main`. · *Open a pull request from a branch, as described in `CONTRIBUTING.md`. No direct pushes to `main`.*
2. Pour le profil, gardez les deux langues alignées et vérifiez le rendu sur [github.com/fayama-ai](https://github.com/fayama-ai) après la fusion. · *For the profile, keep both languages in step and check the rendered page after merging.*
3. Aucun secret, aucune donnée personnelle, aucune information interne ou couverte par un accord de confidentialité. · *No secrets, no personal data, nothing internal or covered by a confidentiality agreement.*

## Liens · Links

- Site web · Website : [fayama-ai.netlify.app](https://fayama-ai.netlify.app)
- Signaler une faille · Report a vulnerability : [`SECURITY.md`](SECURITY.md)
