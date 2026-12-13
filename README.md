# Ring Alarm Outdoor Siren - Alarmo Sync (Z-Wave JS)

Home Assistant automation blueprint to integrate the **Ring Alarm Outdoor Siren** via **Z-Wave JS** with **Alarmo**, replicating native siren behavior across alarm modes:

- **Burglar (`Indicator 13`)**: alarm sound + LED flashing when Alarmo is triggered.
- **Smoke / Fire (`Indicator 14`)**: dedicated sound and LED pattern via optional `binary_sensor` / sensor group.
- **Carbon Monoxide (`Indicator 15`)**: dedicated sound and LED pattern via optional `binary_sensor` / sensor group.
- **Ring Logo Backlight (`Indicator 48`)**: optional toggle (enabled by default) to illuminate the Ring logo during active alarms.
- **Configurable Volume (`1–100`)**: set directly in the blueprint inputs.

## Import into Home Assistant

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2FYOUR-USERNAME%2Fring-outdoor-siren-alarmo%2Fmain%2Fblueprints%2Fautomation%2Fring_outdoor_siren_alarmo.yaml)

Or paste this URL into **Settings > Automations & Scenes > Blueprints > Import Blueprint**:

`https://github.com/YOUR-USERNAME/ring-outdoor-siren-alarmo/blob/main/blueprints/automation/ring_outdoor_siren_alarmo.yaml`

## Requirements

- Home Assistant with **Z-Wave JS** and a **Ring Alarm Outdoor Siren** node.
- **Alarmo** (`alarm_control_panel.*`).
- *(Optional)* Smoke/Fire and Carbon Monoxide `binary_sensor` entities or groups.
