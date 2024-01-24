**Activer l'environnement virtuel**
```
.\venv\Scripts\Activate.ps1
```

**Créer les fichiers de traduction**
```
python manage.py makemessages -a
```

**Compiler les fichiers de traduction**
```
python manage.py compilemessages
```

**Installer les dépendances**
```
pip install -r requirements.txt
```

**Mettre à jour le fichier des dépendances**
```
python -m pip freeze > requirements.txt
```

**Exécuter les tests unitaires**
```
coverage run manage.py test | coverage html
```

**Déployer les fichiers statiques**
```
python manage.py collectstatic
```