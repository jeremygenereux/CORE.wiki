### Table: `Coach`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique du coach.
- **first_name** (`str`, `nullable=False`) : Prénom du coach.
- **last_name** (`str`, `nullable=False`) : Nom de famille du coach.
- **email** (`str`, `unique=True`, `nullable=False`) : Adresse email du coach.
- **password_hash** (`str`, `nullable=False`) : Hash du mot de passe du coach.

### Table: `Device`
- **id** (`str`, `Primary Key`) : Identifiant unique de l’appareil.
- **brand** (`str`, `nullable=True`) : Marque de l’appareil.
- **model** (`str`, `nullable=True`) : Modèle de l’appareil.

### Table: `Game`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique du match.
- **team_id** (`int`, `Foreign Key`) : Identifiant de l'équipe associée au match.
- **start_ts** (`datetime`, `nullable=False`) : Timestamp du début du match.
- **end_ts** (`datetime`, `nullable=True`) : Timestamp de fin du match.
- **is_underway** (`bool`, `default=False`) : Statut indiquant si le match est en cours.

### Table: `HeartRateData`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique des données de rythme cardiaque.
- **device_id** (`str`, `Foreign Key`) : Identifiant de l’appareil.
- **game_id** (`int`, `Foreign Key`) : Identifiant du match.
- **heart_rate** (`int`) : Rythme cardiaque mesuré.
- **timestamp** (`datetime`, `nullable=False`) : Timestamp de la mesure.

### Table: `Line`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique de la ligne.
- **team_id** (`int`, `Foreign Key`) : Identifiant de l'équipe associée.
- **is_offense** (`bool`, `default=True`, `nullable=False`) : Indique si la ligne est offensive.
- **line_number** (`int`, `nullable=False`) : Numéro de la ligne.

### Table: `Player`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique du joueur.
- **team_id** (`int`, `Foreign Key`) : Identifiant de l'équipe.
- **line_id** (`int`, `Foreign Key`, `nullable=True`) : Identifiant de la ligne actuelle du joueur.
- **first_name** (`str`, `nullable=False`) : Prénom du joueur.
- **last_name** (`str`, `nullable=False`) : Nom de famille du joueur.
- **birth_date** (`datetime`) : Date de naissance du joueur.
- **position** (`str`) : Position du joueur (ex: attaquant, défenseur).
- **email** (`str`, `unique=True`, `nullable=True`) : Email du joueur.
- **number** (`int`) : Numéro du joueur sur la glace.

### Table: `PlayerDeviceAt`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique de l'association joueur-appareil.
- **device_id** (`str`, `Foreign Key`) : Identifiant de l’appareil.
- **player_id** (`int`, `Foreign Key`) : Identifiant du joueur.
- **timestamp** (`datetime`, `nullable=False`) : Timestamp de l'association.

### Table: `GameMedicalData`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique des données médicales.
- **player_id** (`int`, `Foreign Key`) : Identifiant du joueur.
- **timestamp** (`datetime`, `nullable=False`) : Timestamp de la collecte de données.
- **max_HR** (`int`, `nullable=False`) : Fréquence cardiaque maximale du joueur.
- **rest_HR** (`int`, `nullable=False`) : Fréquence cardiaque au repos.
- **zone1_min_HR** - **zone5_min_HR** (`int`, `nullable=False`) : Fréquence cardiaque pour chaque zone d’intensité.

### Table: `PlayerState`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique de l'état du joueur.
- **player_id** (`int`, `Foreign Key`) : Identifiant du joueur.
- **game_id** (`int`, `Foreign Key`) : Identifiant du match.
- **state** (`str`, `nullable=False`) : État actuel du joueur (ex : en jeu, en repos).
- **rec_score** (`int`, `nullable=False`) : Score de récupération du joueur.
- **timestamp** (`datetime`, `nullable=False`) : Timestamp de l'enregistrement de l'état.

### Table: `Team`
- **id** (`int`, `Primary Key`, `autoincrement`) : Identifiant unique de l'équipe.
- **coach_id** (`int`, `Foreign Key`) : Identifiant du coach de l'équipe.
- **team_name** (`str`, `nullable=False`) : Nom de l'équipe.
- **primary_color** (`str`, `nullable=False`) : Couleur principale de l'équipe.
- **secondary_color** (`str`, `nullable=False`) : Couleur secondaire de l'équipe.
- **logo** (`str`, `nullable=True`) : Logo de l'équipe.
- **description** (`str`, `nullable=True`) : Description de l'équipe.