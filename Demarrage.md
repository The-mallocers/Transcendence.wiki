## Démarrer l'application

### Via Docker
Pour démarrer le projet via Docker :
```bash
docker-compose up
```

### Sans Docker (via pipenv)
Premierement il faut lancer pipenv:
```bash
pipenv shell
```

Ensuite vous pouvez lancer le server grace a cette commande:
```bash
python manage.py runserver_plus
```

### Port d'exécution
Le serveur Django s'exécute par défaut sur le port 8000. Pour changer de port, utilise la commande suivante :
```bash
python manage.py runserver <PORT>
```