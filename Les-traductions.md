# Les traductions

Les chaînes de caractères contenues dans le projet peuvent être traduites en différentes langues grâce au module **gettext**.

Pensez à installer **gettext** pour pouvoir l'utiliser (pour Windows, vous pouvez le télécharger depuis _https://mlocati.github.io/articles/gettext-iconv-windows.html_).

Pour l'utiliser ensuite, il est nécessaire d'ajouter un marqueur de traduction pour chaque chaînes.

## gettext

```python
help_text="username_help_text"
```

devient

```python
help_text=_("username_help_text")
```

Il faut également importer **gettext** en haut du fichier où des chaînes traduites seront présentes :

```python
from django.utils.translation import gettext as _
```

## Les fichiers de traduction

Une fois que vous aurez marqué quelles chaînes doivent être traduites, entrez la commande suivante dans le répertoire où se trouve _manage.py_ :

```
python manage.py makemessages -a
```

**makemessage** correspond à la commande pour créer et paramétrer les fichiers messages (ayant l'extension **.po**) qui contiendront les traductions des chaînes dans les différentes langues.

Une fois que ces traductions auront été renseignées dans les fichiers, entrez la commande suivante au même endroit que la précédente :

```
python manage.py compilemessages
```

Cette commande compilera les fichiers **.po** en des fichiers **.mo** qui seront utilisés pour rendre les chaînes de caractères traduites dans le site.

## Choisir la langue

La langue utilisée dans le site est déterminée par la variable **LANGUAGE_CODE** présente dans _settings.py_. Modifiez cette variable pour changer la langue utilisée.


