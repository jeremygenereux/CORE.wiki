## Description
L'architecture du projet CORE est modulaire et repose sur une communication efficace entre plusieurs composants principaux :

Frontend : Interface utilisateur réactive développée en Vue.js et TypeScript.
Backend : Serveur Python responsable de l'analyse des données, des interactions avec les capteurs et de la gestion des requêtes.
Base de données : PostgreSQL utilisée pour stocker les données des joueurs, capteurs, et résultats des analyses.
Capteurs : Appareils connectés collectant des données physiologiques en temps réel.

## Schéma de l'Architecture

Les capteurs transmettent les données via une connexion (Bluetooth ou Wi-Fi) au backend.
Le backend analyse les données grâce à des algorithmes et les stocke dans une base PostgreSQL.
Le frontend récupère les données via des API REST exposées par le backend et les affiche aux utilisateurs.
Le diagramme inclura des flèches illustrant les interactions :

Capteurs → Backend : Collecte des données en temps réel.
Backend ↔ Base de données : Stockage et récupération des informations.
Backend ↔ Frontend : API REST pour les requêtes client.

## Technologies Utilisées
Frontend : Vue.js (TypeScript)
Backend : Python avec Flask/FastAPI
Base de données : PostgreSQL via SQLAlchemy
Protocole de communication : HTTP/REST, WebSocket pour les données en temps réel
Capteurs : Compatible avec libusb pour la gestion des connexions matérielles.