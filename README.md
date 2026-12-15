# Mon Projet

Ce projet sert à apprendre Git et GitHub dans le cadre du bootcamp Data Maroc.

## Objectif

Apprendre à versionner du code, travailler avec des branches et collaborer via des Pull Requests.

## Contenu du dépôt

- `README.md` : présentation du projet
- `.gitignore` : fichiers ignorés par Git 

## Commandes Git utilisées

**Initialisation et historique**
- `git init` : initialiser le dépôt
- `git status` : voir l'état du dépôt
- `git add` : ajouter au staging
- `git commit -m` : enregistrer un commit
- `git log --oneline` : afficher l'historique
- `git config` : configurer l'identité (nom, email)

**Branches**
- `git switch -c` : créer une branche et basculer dessus
- `git switch` : changer de branche
- `git branch` : lister les branches
- `git diff` : afficher les modifications avant commit
- `git merge` : fusionner une branche

**GitHub (remote)**
- `git remote add origin` : lier le dépôt local à GitHub
- `git push -u origin main` : premier push avec suivi de branche
- `git push` : pousser les commits
- `git fetch origin` : récupérer les changements distants sans fusionner
- `git merge origin/main` : fusionner les changements récupérés

