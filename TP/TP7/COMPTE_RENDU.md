# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** …  ·  **Membres :** Imane Bellghzal, Walid Faddol  ·  **Date :** 03/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml`, à la racine du dépôt (et non dans `TP/TP7/.github`).

Dernière ligne de `python -m pytest` après la mise en place :

```
(collez ici)
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
(collez ici)
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | |
| durée | |
| étape en échec | |
| étapes et job « skipped » | |
| tests en échec (journal de l'étape rouge) | |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet Actions reste vide : GitHub ne lit les workflows que dans `.github/workflows/` à la racine du dépôt, donc aucun run ne démarre.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Un run rouge signifie qu'une vérification (style, tests, build) échoue : fusionner mettrait du code cassé dans `main`, qui doit toujours passer les tests.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
(collez ici)
```

Réponse de `GET /stats` après vos essais :

```
(collez ici)
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | | |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | | |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

…

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/…/maintai:…
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
(collez ici)
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | |
| l'interface Streamlit | `http://<IP>:8501` | |
| `simulate --url ... --hotter 15` | | |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
(collez ici)
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Au sprint 2, le journal contenait 50 relevés normaux puis 50 relevés chauds : la moyenne était diluée (environ la moitié du décalage de +15 °C). Dans le conteneur, le journal est neuf et ne contient que les relevés chauds, donc l'écart des moyennes est plus grand (proche de 1,5 écart-type).

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | | | |
| version 2 | | | |
| retour arrière | | | |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker, `compose.yaml`, un `.env` (image + clé API) et l'artefact `models/` + `data/`. Il n'y a ni Python, ni code source, ni dépendances installées, ni le `.env` dans Git.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | | | |
| Ce qu'il faut installer ou payer | | | |
| Suivi des expériences | | | |
| Pipeline d'entraînement planifié | | | |
| Mise en service du modèle | | | |
| Surveillance | | | |
| Quand ça vaut la complexité | | | |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Garder notre chaîne (MLflow, DVC, Docker, Actions) : un modèle, une petite équipe, coût nul. On changerait avec plusieurs modèles, des réentraînements planifiés, de nombreux utilisateurs ou des exigences de conformité et de surveillance continue (Azure ML si on est déjà sur Azure, Kubeflow si on a déjà Kubernetes et des équipes pour l'exploiter).

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

L'image est publiée par la CI sur ghcr.io à chaque tag `v*` et tirée par `docker compose`, tandis que le modèle vient de l'artefact `maintai-modele` du même run, avec un `.env` écrit à la main. Le retour arrière consiste à remettre l'ancien tag dans `MAINTAI_IMAGE` puis `docker compose up -d`.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie que le code s'installe sur une machine neuve, respecte le style (ruff), que le modèle s'entraîne, que les tests passent et que l'image se construit. Elle ne vérifie pas que les prédictions sont bonnes sur des données réelles, ni les données de production, ni que le déploiement fonctionne.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Pour ne publier que des versions voulues, numérotées et testées, sans encombrer le registre ni risquer de déployer un état intermédiaire ; le tag donne un nom stable pour le retour arrière.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   De `secrets.GITHUB_TOKEN`, un jeton temporaire généré par GitHub pour chaque run, dont les droits sont fixés par `permissions` (`packages: write`).
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le troisième (le modèle) : `/health` ne dit que « le service répond », et les requêtes peuvent toutes renvoyer 200. Seule la dérive des entrées (`maintai.drift`) peut alerter.

## 8. Le rendu Git

- Lien de la pull request : …
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? oui / non

## 9. Ce qui reste flou

…
