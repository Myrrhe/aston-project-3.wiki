# Certificat SSL

On peut générer un certificat SSL via la commande suivante, depuis le répertoire approprié :

```
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```