
# Comment faire fonctionner le projet

## Prérequis

- **Docker** (dernière version stable)
- **Python 3.13**
- **pipenv** pour la gestion des dépendances via un Pipfile

## Installation

1. **Cloner le dépôt**
   ```bash
   git clone https://github.com/ton-compte/Transcendence.git
   cd Transcendence
   ```

2. **Installer les dépendances**
   Assurez-vous d'avoir **pipenv** installé :
   ```bash
   pip install pipenv
   ```
   Puis installez les dépendances :
   ```bash
   pipenv install
   ```

## Configuration

### Fichier `.env`
Crée un fichier `.env` dans la racine du projet pour configurer les variables d'environnement nécessaires (par exemple, clés API, configurations spécifiques à Django).

Exemple de contenu pour le fichier `.env` :
```env
ENVIRONMENT='PRODUCTION'
DJANGO_SECRET_KEY=your_secret_key
DJANGO_DEBUG='no'
DJANGO_TEMPLATE_DEBUG='no'
```

### Port d'exécution
Le serveur Django s'exécute par défaut sur le port 8000. Pour changer de port, utilise la commande suivante :
```bash
pipenv run python manage.py runserver 8080
```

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

## Vérification / Tests

Vérifie que le serveur est accessible à `http://localhost:8000` (ou le port configuré).

Lance les tests pour vérifier le bon fonctionnement du projet :
```bash
pipenv run python manage.py test
```
