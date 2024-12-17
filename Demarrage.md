## Démarrer l'application

### Via Docker
Pour démarrer le projet via Docker :
```bash
docker-compose up
```

### Sans Docker (via pipenv)
Pour démarrer le serveur Django localement :
```bash
pipenv run python manage.py runserver
```

### Port d'exécution
Le serveur Django s'exécute par défaut sur le port 8000. Pour changer de port, utilise la commande suivante :
```bash
pipenv run python manage.py runserver 8080
```