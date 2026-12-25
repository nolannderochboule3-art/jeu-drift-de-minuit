# Drift de minuit 3D

Jeu de drift en 3D dans le navigateur, et son site Multijeux.

- `index.html` : le site
- `drift.html` : le jeu

## Lancer le site

```
python3 -m http.server 8000
```

Puis ouvrir http://localhost:8000. Une connexion internet est nécessaire : le jeu charge three.js et une police depuis le web.

## Classement entre amis

Il utilise la base de données des artefacts Claude et ne fonctionne donc que là-bas. Ailleurs, le jeu marche sans lui, et les records restent dans le navigateur.
