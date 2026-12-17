# Retour d'expérience (REX) — Samuel — Milestone `v1.0.0`

## Contexte
Participation au nettoyage, à la structuration et à la finalisation du dépôt legacy `inventaire-legacy` vers la version `v1.0.0` en collaboration avec Cédric.

## Ce qui a bien fonctionné
- Travail structuré par issues et branches dédiées avec revues croisées systématiques avant fusion (`Create a merge commit`) et suppression des branches fusionnées.
- Mise en place d'un modèle de Pull Request (`.github/pull_request_template.md`) et d'un fichier `CODEOWNERS` pour standardiser les revues et assigner automatiquement les relecteurs.
- Traçabilité claire des décisions et des corrections sur les branches et Pull Requests.

## Points de vigilance & difficultés rencontrées
- Synchronisation régulière de `main` en local (`git switch main && git pull`) indispensable pour repartir d'une base saine à chaque nouvelle branche.
- Attention aux fins de ligne (`LF` / `CRLF`) sous environnement Windows (Git Bash) lors de la création ou modification de fichiers.
- Coordination des revues et fusions entre binôme afin d'éviter les branches orphelines ou les oublis de suppression après merge.

## Pistes d'amélioration
- Automatiser certaines vérifications (lint, build, règles de contribution) via une intégration continue (CI).
- Garder une convention de nommage stricte et homogène pour les branches, commits et documents de suivi tout au long du projet.
