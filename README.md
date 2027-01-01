# Écran mural Home Assistant pour SONOFF NSPanel Pro 120

[English version](README.en.md)

Un tableau de bord Home Assistant pensé pour l'écran 16:9 du NSPanel Pro 120 : heure en grand, météo animée, température du salon, et surtout le suivi de l'électricité avec **EDF Tempo, solaire, batterie et voiture électrique**.

![Écran d'accueil](docs/images/accueil.png)

## Ce que fait l'écran

- **Accueil** : heure, date, météo animée, vent et rafales, température, production solaire, consommation de la maison, niveau de la batterie avec le sens de charge.
- **Tuiles intelligentes** : la voiture n'apparaît que lorsqu'elle charge (plus de 500 W), le solaire que lorsqu'il produit. Affichage en W sous 1 kW, en kW au-delà.
- **Tempo** : pastille rouge ou blanche le jour même, et couleur du lendemain dès qu'elle est connue.
- **Météo détaillée** : 8 prochaines heures et 5 jours.
- **Consommation** : vues Jour, 7 jours et Mois, avec le coût en euros, la part de la voiture et les gains du solaire et de la batterie.
- **Sonnette** : la vidéo passe en grand pendant une minute quand quelqu'un sonne.
- **Jardin** : la caméra s'affiche quand une personne est détectée.
- **Volets et ambiances** : toucher l'heure propose de fermer les volets, avec confirmation.
- **Mode nuit** : fond noir et heure en gris de 23 h à 7 h. Un appui rallume l'écran deux minutes.

| Météo | Consommation du jour |
|---|---|
| ![Météo](docs/images/meteo.png) | ![Jour](docs/images/consommation-jour.png) |
| **Mois** | **Ambiances** |
| ![Mois](docs/images/consommation-mois.png) | ![Ambiances](docs/images/ambiances.png) |

## Matériel utilisé

| Rôle | Matériel |
|---|---|
| Écran mural | SONOFF NSPanel Pro 120 |
| Mesure électrique (maison et voiture) | Shelly Pro 3EM |
| Batterie | Zendure SolarFlow 2400 AC |
| Solaire | Beem Energy |
| Sonnette | Google Nest Doorbell |
| Caméra du jardin | TP-Link Tapo C310 |
| Autres caméras | Synology Surveillance Station |
| Volets | modules Tuya et SONOFF |
| Température et humidité | capteur SONOFF |

Rien n'est obligatoire à part l'écran : supprimez les tuiles qui ne vous concernent pas.

## Prérequis

- Home Assistant (testé avec 2026.12.4)
- Via HACS : [Mushroom](https://github.com/piitaya/lovelace-mushroom), [card-mod](https://github.com/thomasloven/lovelace-card-mod), [Clock Weather Card](https://github.com/pkissling/clock-weather-card) **version 3** et [Kiosk Mode](https://github.com/NemesisRE/kiosk-mode)
- Pour Tempo : les intégrations RTE Tempo et Tarif EDF
- Le tableau **Énergie** de Home Assistant configuré, avec un prix : il crée le capteur de coût utilisé ici

## Installation

1. Copiez `packages/nspanel.yaml` dans `config/packages/`, et activez les paquets dans `configuration.yaml` si ce n'est pas déjà fait :

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

2. Remplacez les noms d'entités par les vôtres dans les deux fichiers. La liste est dans [docs/entites.md](docs/entites.md).
3. Vérifiez la configuration dans *Outils de développement → YAML*, puis redémarrez Home Assistant.
4. Dans le tableau Énergie, choisissez `sensor.prix_tempo_reel` comme prix du kWh.
5. Réglez `NSPanel abonnement EDF` sur le montant mensuel de votre abonnement. Sans ce réglage, il vaut 0.
6. Créez un tableau de bord vide dont l'adresse est **`nspanel-mural`**, ouvrez *Éditeur de configuration* et collez-y `dashboard.yaml`. Si vous changez cette adresse, changez aussi les liens `/nspanel-mural/...` dans le fichier.

## Affichage sur le NSPanel Pro 120

1. Ouvrez l'adresse IP du panneau dans un navigateur pour accéder à son portail.
2. Ajoutez une page web vers `http://ADRESSE-DE-HOME-ASSISTANT:8123/nspanel-mural/accueil`.
3. Connectez-vous à Home Assistant sur le panneau. Un utilisateur dédié, non administrateur et limité au réseau local, est préférable : l'écran est accessible à toute personne présente.
4. Sur le panneau, mettez sur « Jamais » le verrouillage automatique **et** la veille des paramètres avancés.

La sonnette et le jardin ne s'affichent tout seuls que si cette page est ouverte sur l'accueil.

## Pourquoi un capteur « Prix Tempo réel » ?

Sur mon installation, le capteur de prix de Tarif EDF gardait certains matins la couleur de la veille, de 6 h à 11 h (16 matins sur 65). `sensor.prix_tempo_reel` prend la couleur de RTE, qui change bien à 6 h, et garde l'ancien capteur en secours.

## Limites

- Projet personnel, testé sur **une seule installation**. Le paquet YAML est la conversion de réglages faits dans l'interface : il n'a pas encore été installé tel quel sur un autre Home Assistant.
- Textes et jours en français, règles de prix propres à EDF Tempo.
- « Total EDF » vient du Shelly, pas du Linky : un petit écart avec la facture est normal.
- Les gains du solaire et de la batterie sont déjà déduits du total : ne les retirez pas une deuxième fois.
- Le calcul du gain de la batterie suppose l'intégration Zendure Manager. Adaptez-le à votre matériel.

## Licence

[MIT](LICENSE). Projet indépendant, sans lien avec SONOFF, EDF, RTE, Google ou les autres marques citées. Réalisé avec l'aide de Claude (Anthropic).
