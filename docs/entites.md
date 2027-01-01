# Entités à remplacer / Entities to replace

Cherchez chaque nom dans `dashboard.yaml` et `packages/nspanel.yaml`, et remplacez-le par le vôtre.

| Entité | Rôle | Unité |
|---|---|---|
| `weather.maison` | Météo | |
| `sensor.salon_temperature`, `sensor.salon_humidity` | Température et humidité de la pièce | °C, % |
| `sensor.reseau_puissance` | Puissance prise au réseau (négative si injection) | W |
| `sensor.reseau_energie` | Énergie totale prise au réseau | kWh |
| `sensor.reseau_energie_cost` | Coût, créé par le tableau Énergie (`<capteur réseau>_cost`) | EUR |
| `sensor.solaire_puissance` | Puissance solaire | W |
| `sensor.solaire_production_aujourd_hui` | Production solaire du jour | Wh ou kWh |
| `sensor.voiture_puissance` | Puissance de charge de la voiture | W |
| `sensor.voiture_energie` | Énergie totale de la voiture | kWh |
| `sensor.solarflow_2400_ac_electric_level` | Niveau de la batterie | % |
| `sensor.solarflow_2400_ac_output_home_power` | Décharge de la batterie vers la maison | W |
| `sensor.solarflow_2400_ac_grid_input_power` | Charge de la batterie | W |
| `select.zendure_manager_operation` | Mode de la batterie (`manual` = charge sur le réseau) | |
| `sensor.rte_tempo_couleur_actuelle`, `sensor.rte_tempo_prochaine_couleur` | Couleurs RTE Tempo | |
| `binary_sensor.rte_tempo_heures_creuses` | Heures creuses | |
| `sensor.tarif_<couleur>_tempo_heures_<creuses ou pleines>_ttc` | Les six prix Tempo | EUR/kWh |
| `sensor.tarif_actuel_tempo_9kva_ttc`, `sensor.tarif_tempo_couleur`, `sensor.tarif_tempo_couleur_demain` | Secours si RTE ne répond pas | |
| `sensor.tarif_edf_base_9kva_tarif_base_ttc` | Prix de l'option Base, pour la comparaison | EUR/kWh |
| `cover.volet_*`, `cover.chambre_rideau` | Volets | |
| `binary_sensor.jardin_personne` | Détection d'une personne au jardin | |
| `camera.*` | Caméras | |
| `event.entree_sonnette_carillon` | Appui sur la sonnette | |
| `light.*`, `scene.*`, `remote.*` | Lumières, scènes et télévision des ambiances | |

Les entités `nspanel_*`, `economie_*` et `prix_tempo_reel` sont créées par le paquet : ne les renommez pas.
