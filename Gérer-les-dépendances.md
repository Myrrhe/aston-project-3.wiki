# Gérer les dépendances

## Le fichier *requirements.txt*

Les dépendances du projets sont listées dans le fichier *requirements.txt*.

Ce fichier contient non seulement les bibliothèques nécessaires au fonctionnement du projet, mais également leurs versions.

### Installer les dépendances

Pour installer les dépendances du projet en fonction de *requirements.txt*, exécutez simplement `pip install -r requirements.txt`.

### Modifier les dépendances

Si au cours de l'ajout d'une feature, il est nécessaire d'ajouter une dépendance au projet, alors celle-ci doit se retrouver dans *requirements.txt*.

Pour ce faire, exécutez python `python -m pip freeze > requirements.txt`.

La première partie de la commande (`python -m pip freeze`) génère la liste des dépendances. le chevron **>** indique ensuite où cette liste doit être copiée.

