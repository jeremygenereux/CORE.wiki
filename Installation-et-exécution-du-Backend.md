## Installation

### Venv
Installer une venv Python. La version 3.12 est recommanée. 

### Librairies
Les librairies requises sont spécifiées dans requirements.txt. Il est possible de les installer avec la commande suivante:
```bash
pip install -r requirements.txt
```

### Capteurs
Afin de se connecter avec les capteurs corporels openant, les étapes suivantes sont requises:

- Ajouter la dernière version de libusb https://libusb.info/ dans le dossier de l'exécutable du venv python.

- Installer les drivers libusb https://github.com/libusb/libusb/wiki/Windows#Driver_Installation, fonctionne
bien avec Zadig.

### Base de données
Le backend utilise une base de données PostgreSQL. Il est nécéssaire d'avoir téléchargé et installé PostgreSQL sur votre machine. Il est possible de télécharger PostgreSQL à l'adresse suivante: https://www.postgresql.org/download/


### Variables d'environnement
Le fichier .env.template contient la liste des variables d'environnement requises. Il est nécessaire de créer un fichier .env à la racine du projet et d'y insérer les variables d'environnement requises.

## Exécution
Voici quelques commandes utiles afin de se servir du backend. Elles doivent être exécutées depuis la racine du projet.

Pour démarrer le serveur:
```bash
python -m server.launch_server
```
Pour supprimer et créer les tables de la base de données:
```bash
python -m database.create_database
```
Pour lancer le module de connexion avec les capteurs:
```bash
python -m devices.launch_devices
```