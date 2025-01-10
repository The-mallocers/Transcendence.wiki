## Configuration

### Fichier `.env`
Crée un fichier `.env` dans la racine du projet pour configurer les variables d'environnement nécessaires (par exemple, clés API, configurations spécifiques à Django).

Exemple de contenu pour le fichier `.env` :
```env
ENVIRONMENT='DEVELOPMENT'
DJANGO_SECRET_KEY='your_secret_key'
DJANGO_EXPIRATION_ACCESS_TOKEN='expiration_access_token_time' #time in minute
DJANGO_EXPIRATION_REFRESH_TOKEN='expiration_refresh_token_time' #time in days
DJANGO_DEBUG='True'

ENVIRONMENT='DEVELOPMENT'

#Django settings
DJANGO_SECRET_KEY='your_secret_key'
DJANGO_EXPIRATION_ACCESS_TOKEN='30' #time in minute
DJANGO_EXPIRATION_REFRESH_TOKEN='30' #time in days
DJANGO_DEBUG='True'

#Profile model settings
USERNAME_LENGHT='15'
FIRSTNAME_LENGHT='15'
LASTNAME_LENGHT='20'
```

### Migration
Pour commencer, il faut installer les migrations qui sont deja presentent pour lancer le server. Ca permettrera d'utiliser les mise a jour sur les database
Voici la commande:
```bash
pipenv run python manage.py migrate
```
