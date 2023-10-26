# Les migrations

## Les modèles

Créez un nouveau modèle dans le projet. Ajouter les champs, les méthodes, etc.

```python
class User(AbstractBaseUser, PermissionsMixin, TimestampedModel):
    """The user's model"""

    id = models.UUIDField(primary_key=True, default=uuid.uuid4, editable=False)
```

Une fois le modèle créé, il est temps de générer les fichiers de migations.

## Les fichiers de migrations

Entrez la commande suivante à coté de _manage.py_ :

```
python manage.py makemigrations
```

Cette commande génèrera les fichiers de migrations. Ce sont ces fichiers qui paramétrerons la base de donnée.

Vous pouvez exécuter la commande

```
python manage.py showmigrations
```

pour voir les migrations exécutées ou non.

Une fois que les migrations ont été correctement paramétrées, vous pouvez exécuter

```
python manage.py migrate
```

pour effectuer les migrations.