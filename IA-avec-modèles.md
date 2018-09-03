# Pourquoi utiliser des modèles :

* Explicabilité
* Echanges (entre IA)

# Model Factory

* Modèles polyvalents (ANN, RANN, CANN)
* Modèles "numériques" (ODE, Elec, etc.)
* Modèles composites = composés de plusieurs modèles reliés entre eux
* Modèles "arbitres" = plusieurs modèles et on choisi au final une réponse composée des différentes réponses (majorité, etc.)
* Modèles "au choix" = suivant un paramètre (horizon de prédiction, une partie de l'état ou de l'observation) choisir un modèle parmi une liste

# Comment évaluer un modèle (exemples de critères) :

* Complexité = temps de calcul
* Complexité bis = mémoire consommée (lié au nombre de paramètres ?)
* Capacité de prédiction (comment la mesurer ? elle peut être excellente à très court terme et très mauvaise à long terme ou moyenne jusqu'à l'horizon des prédictions...)
* Distinguer la capacité de prédiction des récompenses de la capacité de prédiction des observations
* Facilité de paramétrage (nombre de paramètres, existence de procédures de calibration ou de moyen de calcul rapide des paramètres, ...)