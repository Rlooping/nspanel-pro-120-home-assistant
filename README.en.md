# Home Assistant wall panel for the SONOFF NSPanel Pro 120

[Version française](README.md)

A Home Assistant dashboard built for the 16:9 screen of the NSPanel Pro 120: large clock, animated weather, room temperature and detailed energy tracking with **solar, home battery, EV charging and the French EDF Tempo tariff**.

![Home screen](docs/images/accueil.png)

## Features

- **Home**: clock, animated weather, wind and gusts, room temperature, solar output, house consumption, battery level with charge direction.
- **Smart tiles**: the EV tile only shows while charging (over 500 W), the solar tile only while producing.
- **Energy**: Day, 7 days and Month views with cost in euros, EV share, and solar and battery savings.
- **Doorbell**: video goes full size for one minute when someone rings.
- **Garden**: the camera pops up when a person is detected.
- **Covers and scenes**: tap the clock to close the covers, with confirmation.
- **Night mode**: black background and dim clock from 11 pm to 7 am. A tap wakes the screen for two minutes.

More screenshots and the hardware list are in the [French README](README.md).

## Requirements

- Home Assistant (tested with 2026.12.4)
- From HACS: Mushroom, card-mod, Clock Weather Card **v3**, Kiosk Mode
- The Energy dashboard set up with a price

## Installation

1. Copy `packages/nspanel.yaml` to `config/packages/` and enable packages in `configuration.yaml`.
2. Replace the entity names in both files with yours: see [docs/entites.md](docs/entites.md).
3. Check the configuration, then restart Home Assistant.
4. Create an empty dashboard with the URL **`nspanel-mural`**, open the raw configuration editor and paste `dashboard.yaml`.
5. In the panel's web portal, add a web page pointing to `http://YOUR-HOME-ASSISTANT:8123/nspanel-mural/accueil`.

Not on EDF Tempo? Replace `sensor.prix_tempo_reel` with your own price sensor and remove the Tempo tile and badges.

## Limitations

Personal project, tested on **one installation only**. The YAML package was converted from settings made in the UI and has not yet been installed as is on another system. The interface is in French.

## License

[MIT](LICENSE). Independent project, not affiliated with SONOFF, EDF, RTE, Google or any other brand mentioned. Made with the help of Claude (Anthropic).
