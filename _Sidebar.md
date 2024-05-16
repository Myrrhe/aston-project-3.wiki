**Lancer le serveur avec le certificat SSL**
```
python manage.py runserver
```

**Lancer le serveur avec le certificat SSL**
```
python manage.py runserver_plus --cert-file c:/certs/cert.pem --key-file c:certs/key.pem 8000
```

**Lancer le serveur avec un certificat SSL automatique (Werkzeug)**
```
python manage.py runserver_plus --key-file selftest-key --cert-file selftest-cert localhost:8000
```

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

OU

```
python manage.py launch_tests
```

**Déployer les fichiers statiques**
```
python manage.py collectstatic
```