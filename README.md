# Tablée — pages publiques

Les deux pages qu'App Store Connect exige pour publier une app, plus une page
d'accueil qui y mène.

| Fichier | Champ App Store Connect |
|---|---|
| `confidentialite.html` | Politique de confidentialité (obligatoire) |
| `assistance.html` | Assistance (obligatoire) |
| `index.html` | — racine du site |

Trois fichiers HTML autonomes : pas de dépendance, pas de build, pas de script.
Servis tels quels par GitHub Pages depuis la branche `main`.

Le code de l'app n'est pas ici. Ce dépôt ne contient que ce qui doit être
public.

## Modifier une page

Éditer le fichier, pousser sur `main` : GitHub Pages republie tout seul en une
minute environ. L'assistance renvoie à la confidentialité par un lien relatif —
garder les fichiers à la racine.
