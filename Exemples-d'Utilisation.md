# Exemples d'Utilisation de l'API

### Exemple d’Endpoint pour Récupérer les Joueurs d'une Équipe
**Endpoint** : `/team/{team_id}/players`  
**Méthode** : `GET`  
**Description** : Récupère la liste des joueurs pour une équipe donnée.  
**Réponse** :
```json
[
  {
    "id": 1,
    "first_name": "Nick",
    "last_name": "Suzuki",
    "position": "C",
    "number": 14
  },
  "..."
]
```

## Exemples de Requêtes SQL

### Requête de Sélection des Joueurs
```sql
SELECT * FROM Player WHERE team_id = <team_id>;
```

### Requête pour Ajouter un Nouveau Dispositif
```sql
INSERT INTO Device (id, brand, model) VALUES ('552-26', 'COOSPO', 'HW9');
```

### Requête pour Mettre à Jour l'État d'un Joueur
```sql
UPDATE PlayerState 
SET state = 'en repos', rec_score = 85 
WHERE player_id = <player_id> AND game_id = <game_id>;
```

### Requête pour Supprimer un Match
```sql
DELETE FROM Game WHERE id = <game_id>;
```

### Requête pour Obtenir les Données de Fréquence Cardiaque d'un Joueur
```sql
SELECT heart_rate, timestamp 
FROM HeartRateData 
WHERE device_id = <device_id> AND game_id = <game_id> 
ORDER BY timestamp DESC;
```

### Requête pour Obtenir la Liste des Joueurs d'une Équipe
```sql
SELECT id, first_name, last_name, position, number 
FROM Player 
WHERE team_id = <team_id>;
```

### Requête pour Associer un Appareil à un Joueur
```sql
INSERT INTO PlayerDeviceAt (device_id, player_id, timestamp) 
VALUES ('552-26', <player_id>, NOW());
```