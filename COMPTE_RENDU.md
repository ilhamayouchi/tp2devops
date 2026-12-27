# Compte rendu de TP : workflow collaboratif Git / GitHub

Nom : ____________   Date : ____________

## 1. Environnement
GitHub a été **simulé** par un dépôt Git nu local (`travail/depot-distant.git`). Les Pull Requests, la revue et l'approbation n'existent pas en local : les fusions ont été faites avec `git merge --no-ff`. Les identités « Developpeur 1 / 2 » sont fictives et configurées avec `--local`.

## 2. Déroulement
| Étape | Réalisation | Résultat |
|---|---|---|
| Configuration et dépôt | `git config`, `git init`, `git branch -M main` | branche `main` |
| Dépôt distant | `git remote add origin`, `pull`, `push` | README et `app.js` sur `main` |
| Dév 1 | branche `feature/salutation` | fonction `saluer` |
| Dév 2 | `clone`, branche `feature/compteur`, `push` | fonction `compterMots` |
| Synchronisation | `fetch`, `branch -r`, `push` | les deux branches sont visibles |
| PR 1 | fusion de `feature/compteur` dans `main` | `main` avance |
| Conflit | `git merge main` dans `feature/salutation` | conflit sur `app.js`, résolu |
| Revue | commit `docs:` avec le commentaire demandé | PR 2 mise à jour |
| PR 2 | fusion dans `main` | les deux fonctions sont présentes |
| Nettoyage | suppression locale et distante, `fetch --prune` | il ne reste que `main` |

Les commandes et leurs sorties sont dans `travail/journal.txt`.

## 3. Observation sur l'énoncé
Dans l'ordre exact de l'énoncé, `git merge main` répond **« Already up to date »** : `feature/compteur` a été poussée mais pas fusionnée dans `main`, il ne peut donc pas y avoir de conflit. La PR de `feature/compteur` a donc été fusionnée **avant** la résolution du conflit, et non à la fin.

## 4. Conflit (contenu réel, avant résolution)
```
<<<<<<< HEAD
function saluer(nom) {
  return `Bonjour, ${nom} !`;
}

console.log(saluer("Alice"));
console.log(saluer("Bob"));
=======
function compterMots(texte) {
  return texte.split(" ").length;
}

console.log("Nombre de mots :", compterMots("Bonjour le monde"));
>>>>>>> main
```
Résolution : conserver `saluer` et `compterMots`, puis `git add app.js` et `git commit`.
L'appel `saluer("Bob")` est retiré, comme dans la solution de l'énoncé.

## 5. Description des Pull Requests
**PR 1 : feat: ajout de la fonction compterMots** (`feature/compteur` vers `main`)
Ajoute le comptage des mots d'un texte dans `app.js`.

**PR 2 : feat: ajout de la fonction saluer** (`feature/salutation` vers `main`)
- Ajout de `saluer(nom)` et de son commentaire.
- Résolution du conflit avec le travail de `feature/compteur`.
- Test : `node app.js` affiche `Bonjour, Alice !` puis `Nombre de mots : 3`.

## 6. Conclusion
Les branches isolent le travail de chacun. Synchroniser souvent avec `main` révèle les conflits tôt, et la revue de code valide les changements avant leur intégration.
