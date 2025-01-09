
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
3. **Installer le package dev**
   ```bash
   pipenv install --dev
   ```
