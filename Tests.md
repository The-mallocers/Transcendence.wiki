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
python manage.py dumpdata shared.User > my_fixture.json
```
On peut ajouter les modele qu'on veux mettre dans la base de données temporaire en ajouter les models qu'on souhaite a la suite.
Ca va prendre les données dans la DB principale du modele user et le mettre dans un fichier `my_fixture.json`
On pourra les modifier par la suite pour mettre ce que l'on souhaite

Si la base de donne de base est vide, voici un exemple de donne a mettre dans le ficheir `my_fixture.json`
```json
[
  {
    "model": "shared.user",
    "pk": "3dff907e-8d80-4f28-a8ce-1905f61193ed",
    "fields": {
      "session_user": "8c4321fc-e654-4e5f-bb63-b419adf55c86",
      "is_admin": false,
      "first_name": "John",
      "last_name": "JOHN",
      "nickname": "John12",
      "email": "jhon.json@test.fr",
      "password": "$2b$12$Af.OG9lTI.35Etd6PdoUreDZW5BtGbd4B6atXWQjnNCJN4h0j/r26",
      "avatar": "/img/img.png",
      "created_at": "2024-12-17T13:39:38.784Z",
      "update_at": "2024-12-17T13:39:38.784Z"
    }
  }
]
```
Le mot de passe pour ce user est: `1234`

## Démarage du server test

Il faut chargé les données du fichier `my_ficture.json` dans la DB temporaire, ca ce fait avec cette commande:
```bash
pipenv run python manage.py loaddata my_fixture.json 
```

Pour lancer le server en mode test:
```bash
pipenv run python manage.py testserver --noinput my_fixture.json
```

A chaque fois que le server est lancer en mode test, l'ancienne base de données est supprimer, pour garder les données il faut les mettre dans le fichier `my_fixture.json`

