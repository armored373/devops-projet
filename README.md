# devops-projet

API de gestion de tâches (Node.js, Express) fournie pour le projet DevOps en binôme.
L'application est complète et testée : votre travail porte uniquement sur le pipeline CI/CD
et sur la façon de travailler à deux avec GitHub.

![CI/CD](https://github.com/armored373/devops-projet/actions/workflows/ci-cd.yml/badge.svg?branch=main)

**Binôme :** Remy BONCHE ([@armored373](https://github.com/armored373)) et Mathieu HUYNH KIM LINH ([@nomosv](https://github.com/nomosv))

## Pipeline CI/CD

Le workflow `.github/workflows/ci-cd.yml` se lance à chaque pull request vers `main` et à chaque fusion sur `main`.

| Job | Rôle | Où |
| --- | --- | --- |
| `ci` | Lint et tests en parallèle sur Node.js 22 et 24 (matrice). Échoue si la couverture des lignes est inférieure à 80 %. Construit et publie l'artefact `app.zip` (une seule fois, sur Node 24). | GitHub (ubuntu-latest) |
| `deploy-staging` | Déploie automatiquement sur le port 3001, puis test de fumée : `/health`, commit déployé, création puis lecture d'une tâche. | Runner auto-hébergé |
| `deploy-production` | Déploie sur le port 3002 après approbation, puis test de fumée en lecture seule. | Runner auto-hébergé |
| `release` | Crée une release GitHub numérotée `v1.0.N` après chaque mise en production réussie. | GitHub (ubuntu-latest) |

Le workflow `.github/workflows/rollback.yml`, lancé à la main, reconstruit une ancienne release et la remet en production, après approbation.

## Environnements

| Environnement | Port | Déploiement |
| --- | --- | --- |
| `staging` | 3001 | Automatique après chaque fusion sur `main` |
| `production` | 3002 | Approbation obligatoire de l'autre membre (*Prevent self-review*) |

## Règles de travail

- Aucun push direct sur `main` : tout passe par une pull request.
- Chaque PR doit être approuvée par l'autre membre (une approbation requise).
- Les checks `ci (22)` et `ci (24)` doivent être verts pour pouvoir fusionner.
- Une issue par mission ou livraison, fermée par la PR (`Closes #N`).
- Dependabot propose chaque semaine les mises à jour npm et GitHub Actions. Ses PR suivent les mêmes règles.

## Démarrer

Prérequis : Node.js 22 ou plus (déjà installé dans GitHub Codespaces).

```bash
npm ci          # installe exactement les versions du package-lock.json
npm run lint    # vérifie le style du code
npm test        # lance les 12 tests
npm start       # démarre l'API sur http://localhost:3000
```

## Routes

| Route | Rôle | Réponses |
| --- | --- | --- |
| `GET /` | Message et version déployée | 200 |
| `GET /health` | État de l'application | 200 |
| `GET /tasks` | Liste des tâches | 200 |
| `POST /tasks` | Crée une tâche à partir de `{ "title": "..." }` | 201, 400 |
| `GET /tasks/:id` | Lit une tâche | 200, 404 |
| `PATCH /tasks/:id` | Modifie `done` à partir de `{ "done": true }` | 200, 400, 404 |
| `DELETE /tasks/:id` | Supprime une tâche | 204, 404 |

Les tâches sont gardées en mémoire : la liste repart à zéro à chaque redémarrage.
La version affichée par `GET /` vient de la variable d'environnement `APP_VERSION`.

## Exemples

```bash
curl -s localhost:3000/tasks
curl -s -X POST localhost:3000/tasks -H 'Content-Type: application/json' -d '{"title":"Préparer la démo"}'
curl -s -X PATCH localhost:3000/tasks/1 -H 'Content-Type: application/json' -d '{"done":true}'
curl -s -X DELETE localhost:3000/tasks/1 -o /dev/null -w '%{http_code}\n'
```
