# Test unitaires

Toute chose doit être testées. Les tests de cette application servent à vérifier que les différentes fonctionnalités fonctionnent, et continuent de fonctionner lors de l'évolution du site.

## Les tests

### Créer ou modifer un test

Un test unitaire est un test intervenant sur un petite partie du code source. Il cherche à vérifier que le cours d’exécution a bien le comportement attendu à l'échelle atomique.

Pour ajouter un test unitaire, créez ou modifiez un fichier dans le répertoire *tests* de l'application. Les fichiers des tests unitaires doivent, autant que possible, avoir la même structure que les fichiers du site.

Ici, les tests unitaires seront des classes héritant de **TransactionTestCase**, et ayant une ou plusieurs méthodes préfixées par **test**. Ces méthodes seront appelées lorsque les tests seront exécutés.

Notez que les tests unitaires peuvent également avoir une méthode **setUp**, appelée au début du test, et **tearDown**, appelée à la fin. Ces méthodes permettent de préparer les différentes données avant l'exécution du test.

> Note importante : Les tests unitaires utilisent chacun leurs propre base de donnée.

### Lancer les tests

Pour exécuter les tests unitaires, lancez la commande suivante :

```
coverage run manage.py test | coverage html
```

## Coverage

### Définition

Si un morceau du code n'est pas testé, on dit qu'il n'est pas couvert. Inversement, un morceau du code qui est exécuté lors des test est couvert.

La **couverture totale** (le _coverage_) du code source représente le pourcentage de code qui est couvert. Autrement dit, si l'application est rigoureusement testée unitairement ou non.

### Vérifier le coverage

Vous pouvez regarder la couverture du code dans le fichier _htmlcov/index.html_. Vous pourrez ainsi voir quels parties du code sont lancés lors des tests unitaires.

> Prenez bien soin de tester les bloc **if** dans les deux cas. En effet, la couverture ne sera pas totale, si, par exemple, un bloc _if_ est toujours en vrai lors des tests (même s'il n'a pas de bloc _else_ correspondant).
