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