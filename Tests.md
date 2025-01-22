# Vérification / Tests

Vérifie que le serveur est accessible à `http://localhost:8000` (ou le port configuré).

Lance les tests pour vérifier le bon fonctionnement du projet :
```bash
pipenv run python manage.py test
```



# Server test

On peut lancé une version du server en mode test avec une `base de données temporaire`

## Base de données temporaire

Creation du fichier de base pour la base de données a partir de la base de donné de base:
```bash
python manage.py dumpdata > my_fixture.json
```
On peut ajouter les modele qu'on veux mettre dans la base de données temporaire en ajouter les models qu'on souhaite a la suite.
Ca va prendre les données dans la DB principale du modele user et le mettre dans un fichier `my_fixture.json`
On pourra les modifier par la suite pour mettre ce que l'on souhaite

## Démarage du server test

Il faut chargé les données du fichier `my_ficture.json` dans la DB temporaire, ca ce fait avec cette commande:
```bash
python manage.py loaddata my_fixture.json 
```

Pour lancer le server en mode test:
```bash
python manage.py testserver --noinput my_fixture.json
```

A chaque fois que le server est lancer en mode test, l'ancienne base de données est supprimer, pour garder les données il faut les mettre dans le fichier `my_fixture.json`

