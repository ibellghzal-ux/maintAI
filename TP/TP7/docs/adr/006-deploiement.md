# ADR 006 : Déployer MaintAI par image Docker publiée sur ghcr.io

Date : 03/12/2026 · Auteurs : Imane Bellghzal, Walid Faddol

## Contexte
Jusqu'au TP6, l'image Docker de MaintAI n'existait que sur le PC qui l'avait construite, et les tests ne tournaient que si quelqu'un pensait à lancer pytest. Le chef de projet exige que la version en service soit une version testée, déployable sur une autre machine sans Python ni code source, et remplaçable par la précédente en une minute.

## Options étudiées
1. **Copier le code et construire l'image sur chaque PC** : simple, mais chaque machine doit avoir le code, Python et du temps de build ; rien ne garantit que la version déployée est celle qui a passé les tests.
2. **Publier l'image sur ghcr.io depuis la CI, sur un tag `v*`, et la tirer avec `docker compose`** : une seule image, construite après des tests verts, identique partout ; il faut un compte GitHub et rendre le paquet public (ou s'authentifier).
3. **Plateforme complète (Kubeflow, Azure ML)** : suivi, déploiement et surveillance intégrés, mais lourd à installer ou payant, disproportionné pour un seul modèle.

## Décision
Option 2. Un tag `vX.Y.Z` déclenche GitHub Actions : tests verts, puis `docker build` et publication de `ghcr.io/<compte>/maintai:<tag>` (le mot de passe vient du `GITHUB_TOKEN` fourni par GitHub, jamais écrit dans `ci.yml`). Sur le PC de déploiement, il suffit de Docker, du dossier `deploy/` (`compose.yaml`), d'un `.env` écrit à la main (`MAINTAI_IMAGE`, clé API) et de l'artefact `maintai-modele` du même run (`models/`, `data/`). `docker compose up -d` démarre l'API (8000) et l'interface (8501).
Retour arrière : remettre l'ancien tag dans `MAINTAI_IMAGE` (`.env`) puis `docker compose up -d` ; l'ancienne image est déjà publiée, donc l'opération prend environ une minute.

## Conséquences
- Facilite : version testée garantie, déploiement reproductible, retour arrière rapide, aucune installation de Python sur la machine cible.
- Rend plus difficile : le modèle n'est pas dans l'image et doit être récupéré à la main depuis l'artefact (risque d'incohérence entre image et modèle) ; le `.env` et la clé API sont gérés à la main ; le paquet doit être public ; les artefacts de la CI expirent.
- À surveiller : la dérive des données (`python -m maintai.drift`), le journal et `/stats` ; si on multiplie les modèles ou les machines, revoir ce choix (registre de modèles, plateforme type Azure ML ou Kubeflow).
