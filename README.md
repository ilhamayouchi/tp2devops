# Workflow Git Collaboratif : De la branche au Pull Request

<img width="946" height="838" alt="Workflow Git collaboratif" src="https://github.com/user-attachments/assets/1e14d2fa-a56f-4b0d-aa63-4ffadc771f19" />

## Objectif
Apprendre à travailler à plusieurs avec Git et GitHub : branches, synchronisation, conflits et Pull Requests.

## Étapes du TP
1. Initialiser le dépôt local et le lier à GitHub.
2. Créer les branches `feature/salutation` et `feature/compteur`.
3. Synchroniser avec `git fetch` et `git pull`.
4. Résoudre le conflit sur `app.js`.
5. Relire et fusionner les changements (Pull Requests simulées en local).
6. Supprimer les branches fusionnées.

## Lancer le projet
```bash
node app.js
```

Résultat :
```
Bonjour, Alice !
Nombre de mots : 3
```

## Commandes principales
| Commande | Rôle |
|---|---|
| `git checkout -b nom` | Créer une branche |
| `git add` / `git commit` | Enregistrer les changements |
| `git push` / `git pull` | Envoyer / récupérer |
| `git merge` | Fusionner des branches |
