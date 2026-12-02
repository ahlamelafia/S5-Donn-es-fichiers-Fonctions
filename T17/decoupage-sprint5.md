# Découpage du sprint 5

## Mission globale

Créer une page PHP modulaire qui charge une liste d’articles stockée dans un tableau et l’affiche proprement dans la page d’accueil du Blog.

## Plan des sous-tâches

| Étape | Action | Fichier cible | Condition de validation |
|---|---|---|---|
| 1 | Déclarer un tableau contenant 3 articles | `data/articles.php` | Le fichier contient un tableau `$articles` avec 3 articles valides. |
| 2 | Créer une fonction de formatage d’un article | `includes/functions.php` | La fonction reçoit un article en paramètre et renvoie son HTML. |
| 3 | Inclure les données et afficher les articles avec `foreach` | `index.php` | La boucle parcourt les 3 articles sans erreur PHP. |
| 4 | Tester et vérifier l’affichage des articles | Navigateur Web | Les 3 articles s’affichent avec leur titre et leur résumé, sans erreur PHP. |

## Ordre et dépendances

Les sous-tâches sont organisées dans un ordre logique :

1. Préparer les données des articles.
2. Créer la fonction de formatage.
3. Intégrer les données et la fonction dans la page d’accueil.
4. Vérifier le résultat dans le navigateur.

Chaque sous-tâche doit être validée avant de passer à la suivante.

## Vérification finale

La dernière sous-tâche est consacrée à la recette visuelle et au test.

Le résultat attendu est l’affichage correct des 3 articles sur la page d’accueil du Blog, avec leur titre et leur résumé, sans message d’erreur PHP.