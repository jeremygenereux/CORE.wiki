## Description de l'Algorithme
L'algorithme de CORE analyse les données physiologiques des joueurs en temps réel pour calculer un **Score de Récupération** (recScore). Ce score indique si un joueur est prêt à retourner sur la glace, optimisant ainsi la gestion des rotations.

---

## Détails de l'Algorithme

### 1. Entrées
L'algorithme utilise plusieurs paramètres comme entrées :
- **Fréquence cardiaque (HR)** : Mesurée en temps réel par les capteurs.
- **Variabilité de la fréquence cardiaque (HRV)** : Indicateur clé de fatigue et de récupération.
- **Données de base spécifiques au joueur** :
  - **HR au repos** : Fréquence cardiaque en état de repos.
  - **HR max** : Fréquence cardiaque maximale.

### 2. Calcul du recScore
L'algorithme suit plusieurs étapes :

#### a. Normalisation des données
Les données de fréquence cardiaque sont normalisées pour tenir compte des limites individuelles :
`HR_normalisé = (HR - HR_repos) / (HR_max - HR_repos)`

#### b. Analyse de la variabilité cardiaque (HRV)
Une faible HRV indique une fatigue élevée, augmentant le temps nécessaire pour récupérer.

#### c. Pondération des scores
Le score final est calculé en combinant les données normalisées :
`recScore = 100 - (a * HR_normalisé + b * HRV_inverse)`

- \(a\) et \(b\) sont des coefficients ajustés pour équilibrer l'importance des paramètres.

### 3. Résultats
- **recScore proche de 100** : Le joueur est complètement récupéré.
- **recScore faible** : Le joueur est encore en phase de récupération.

---

## Application du recScore
Le **recScore** est présenté à l'entraîneur dans une interface intuitive :
- Permet de planifier les rotations en temps réel.
- Offre une visualisation rapide de l’état des joueurs.
- Réduit les risques de fatigue excessive et de blessures.

---

## Glossaire des Termes
- **HR (Heart Rate)** : Fréquence cardiaque.
- **HRV (Heart Rate Variability)** : Mesure de la variation entre les battements cardiaques.
- **recScore** : Score de récupération permettant de déterminer l'état de forme d'un joueur.
- **Récupération Active** : Phase durant laquelle un joueur repose pour optimiser sa performance future.