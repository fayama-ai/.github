# Contribuer · Contributing

Merci de contribuer aux projets de FAYAMA.AI. Ces règles s'appliquent à tous les dépôts de l'organisation, sauf si un dépôt fournit son propre `CONTRIBUTING.md`.

*Thank you for contributing to FAYAMA.AI. These rules apply to every repository in the organisation unless a repository provides its own `CONTRIBUTING.md`.*

## Flux de travail · Workflow

1. Créez une branche depuis `main` : `feat/…`, `fix/…`, `docs/…`, `data/…`, `model/…` ou `chore/…`.
2. Faites des commits courts au format [Conventional Commits](https://www.conventionalcommits.org/fr/) : `feat: ajoute l'indice NDVI mensuel`.
3. Ouvrez une Pull Request vers `main`, remplissez le modèle et demandez au moins une relecture.
4. Fusionnez en *squash* une fois la relecture approuvée et les tests au vert.

## Données et secrets · Data and secrets

- **Ne versionnez jamais** de données personnelles (noms, téléphones, coordonnées GPS de ménages, identifiants d'enquête), de données brutes d'enquête ni de secrets (clés d'API, mots de passe, fichiers `.env`).
- Les données sont stockées hors de Git ; le dépôt ne contient que le code et la description des sources.
- Si un secret ou une donnée sensible a été poussé par erreur, prévenez immédiatement les responsables : supprimer le commit ne suffit pas.

*Never commit personal data, raw survey data or secrets. If one was pushed by mistake, alert the maintainers immediately: deleting the commit is not enough.*

## Qualité · Quality

- Le code est testé (`tests/`) et passe l'intégration continue.
- Toute nouvelle fonctionnalité est documentée dans le `README.md` du dépôt ou dans `docs/`.
- Les modèles d'IA sont livrés avec leurs métriques d'évaluation et une description des données d'entraînement.
