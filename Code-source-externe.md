# Code source externe

Si vous incluez une balise **script** pointant vers une source externe, assurez-vous des éléments suivants :

* L'url est bien en HTTPS (et pas en HTTP)

* La balise possède un attribut **crossorigin** dont la valeur est à **anonymous**

* La balise possède un attribut **integrity** dont la valeur est le **hash de l'intégrité du script**

Le hash de l'intégrité du script peut-être généré [ici](https://www.srihash.org/).

La balise script correctement implémentée doit donc avoir le format suivant :

```html
<script src="https://code.jquery.com/jquery-3.6.0.slim.min.js" integrity="sha256-u7e5khyithlIdTpu22PHhENmPcRdFiHRjhAuHcs05RI=" crossorigin="anonymous"></script>
```

Toutes ces précautions servent à éviter les failles de sécurité. Si elles ne sont pas respectées, une alerte gérée par **CodeQL** sera déclenchée lorsque vous pousserez votre code sur Github.

Référence : [https://codeql.github.com/codeql-query-help/javascript/js-functionality-from-untrusted-source/](https://codeql.github.com/codeql-query-help/javascript/js-functionality-from-untrusted-source/)