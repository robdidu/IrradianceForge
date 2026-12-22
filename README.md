# ☀️ IrradianceForge

**[English](#english)** · **[Deutsch](#deutsch)**

A single-file web app (no build, no dependencies, runs on GitLab Pages, GitHub Pages or straight from disk) that generates a ready-to-use **Home Assistant YAML package** for solar yield forecasting via the free **[Open-Meteo](https://open-meteo.com) `global_tilted_irradiance` API**.

**Version:** v0.1 (pre-release)

Define any number of PV fields / inverter groups — each with its own tilt, azimuth, peak power, inverter clipping limit and shading windows — and IrradianceForge emits REST raw sensors (one per unique tilt/azimuth pair) plus Jinja2 template sensors.

Every installation gets exactly these **5 Jinja2 template sensors**:

| Sensor | Unit | Meaning |
|---|---|---|
| `sensor.irradiance_forge_yield_today` | kWh | Forecast yield for today |
| `sensor.irradiance_forge_yield_remaining_today` | kWh | Remaining yield for the rest of today |
| `sensor.irradiance_forge_yield_tomorrow` | kWh | Forecast yield for tomorrow |
| `sensor.irradiance_forge_yield_day_3` | kWh | Forecast yield for the day after tomorrow |
| `sensor.irradiance_forge_power_now` | W | Power estimate for the current hour |

Leave the inverter limit empty for uncapped module yield — ideal for **DC-coupled home storage** (Marstek B2500, Anker Solix, Zendure SolarFlow …), which charges from the unlimited module power. With adequately sized DC storage you should leave the inverter limit empty, because the storage capacity, not the inverter, is the bottleneck. If you set an inverter limit, the same 5 sensors are capped at the inverter limit for AC clipping.

Entity IDs are always English; display names are localized. Built-in i18n for **DE · EN · NL · FR · ES · IT** with automatic browser-language detection and an instant language switcher.

## Features

- 🌍 **One API call per unique (tilt, azimuth) pair** — Open-Meteo rejects comma-separated lists for `tilt`/`azimuth` ("Expected Float"), so fields with identical geometry share one request while each URL uses single float values; `forecast_days=3&timezone=auto`.
- 🧮 **Per-field hourly calculation in Jinja2**: `P = (GTI / 1000) × Wp × (1 − system losses)`, then shading factor (residual diffuse light), then inverter clipping (`[P, limit] | min`). Shading windows are evaluated per **minute** (`HH:MM`).
- 📦 **Always a plain JSON object**: since every request carries a single tilt/azimuth, Open-Meteo never returns the multi-location JSON array — each raw sensor just uses `json_attributes: ["hourly"]`, no `json_attributes_path` or dotted-path hacks needed. The in-browser preview fetches all pair URLs in parallel with `Promise.all` and caches each independently.
- 📍 **Paste any common location format** — copied Google Maps coordinates (`52.535196, 13.553524`), Maps URLs (`@lat,lon`, `!3d/!4d`, `?q=`), degrees/minutes/seconds and N/S/E/W notation are parsed into latitude/longitude automatically.
- 🕶 **Automatic dark & light mode** (`prefers-color-scheme`), responsive down to phone width.
- 📋 Copy to clipboard / download as `irradiance_forge.yaml`.
- ☕ Support IrradianceForge on [Ko-fi](https://ko-fi.com).

## Usage / Installation

1. Configure location, system losses and your PV fields on the page.
2. Click **Generate YAML** → copy or download `irradiance_forge.yaml`.
3. On a Home Assistant (core) installation, enable packages in `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
4. Save the file as `config/packages/irradiance_forge.yaml` (use the `.yaml` extension, not `.yml`). On Home Assistant OS, install `File editor` or `Studio Code Server` under **Settings → Apps → App Store**; `File editor` displays `/config` as `/homeassistant` – both are the same folder, so do not create a nested `/homeassistant/config/packages/` folder.
5. Check the configuration under **Settings → Tools → YAML**, then restart Home Assistant under **Settings → System → Restart**. A full restart is required when adding `homeassistant: packages:` for the first time and whenever new `rest:` sensors are added – reloading YAML alone is not sufficient.
6. Filter **Settings → Tools → States** for `irradiance_forge`: you get 5 template sensors plus 1 raw sensor `sensor.irradiance_forge_raw_<n>` per unique (tilt, azimuth) pair. Use the built-in **Filter entities** field instead of browser `Ctrl+F` (the States table is virtualized); the `c` quick-bar shortcut is an alternative.

## Data source & attribution

Solar generation estimates calculated by IrradianceForge using weather data by
[Open-Meteo.com](https://open-meteo.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

**Disclaimer:** All values are non-binding estimates based on weather models.
No guarantee and no liability for economic or technical decisions.

---

## Deutsch

Eine Single-File-Web-App (kein Build, keine Abhängigkeiten, läuft auf GitLab Pages, GitHub Pages oder direkt per Doppelklick), die ein fertiges **Home-Assistant-YAML-Package** für die Solarertrags-Prognose über die kostenlose **[Open-Meteo](https://open-meteo.com)-API** (`global_tilted_irradiance`) erzeugt.

**Version:** v0.1 (Vorabversion)

Beliebig viele Modulfelder / Wechselrichter-Gruppen mit eigener Neigung, Azimut, Leistung, WR-Limit (Clipping) und Verschattungs-Zeitfenstern ergeben `rest`-Ro-Sensoren (einer pro eindeutiger Neigungs-/Azimut-Kombination) plus immer genau **5 Jinja2-`template`-Sensoren**:

- `sensor.irradiance_forge_yield_today` – Ertrag heute (kWh)
- `sensor.irradiance_forge_yield_remaining_today` – Rest-Ertrag heute (kWh)
- `sensor.irradiance_forge_yield_tomorrow` – Ertrag morgen (kWh)
- `sensor.irradiance_forge_yield_day_3` – Ertrag übermorgen (kWh)
- `sensor.irradiance_forge_power_now` – aktuelle Leistung (W)

WR-Limit leer lassen für den unbegrenzten Modulertrag – ideal für **DC-gekoppelte Heimspeicher** (Marstek B2500, Anker Solix, Zendure SolarFlow …), die direkt mit der unbegrenzten Modulleistung laden. Bei ausreichend dimensioniertem DC-Speicher das WR-Limit weglassen, denn dann begrenzt die Speichermenge und nicht der Wechselrichter. Ist ein WR-Limit gesetzt, werden dieselben 5 Sensoren für die AC-Abregelung auf das Limit gekappt.

Die Entity-IDs bleiben immer englisch, die Anzeigenamen (`name`) sind übersetzt. Integrierte Sprachen: **DE · EN · NL · FR · ES · IT** – mit automatischer Browser-Spracherkennung und sofort umschaltender Oberfläche.

### Funktionen

- 🌍 **Ein API-Aufruf pro eindeutiger (Neigung, Azimut)-Kombination** – Open-Meteo lehnt kommagetrennte Listen für `tilt`/`azimuth` ab („Expected Float“); Felder mit identischer Geometrie teilen sich einen Request, jede URL enthält einzelne Fließkommawerte; `forecast_days=3&timezone=auto`.
- 🧮 Stundengenaue Jinja2-Formel: `Rohleistung = (GTI / 1000) × Wp × (1 − Systemverluste)`, danach Schatten-Restfaktor und Wechselrichter-Clipping; Verschattungsfenster werden auf die **Minute** genau geprüft.
- 📦 **Immer ein normales JSON-Objekt**: Da jeder Request nur eine Neigung/Azimut enthält, liefert Open-Meteo nie das Multi-Standort-Array – jeder Ro-Sensor nutzt einfach `json_attributes: ["hourly"]` ohne `json_attributes_path`. Die Browser-Vorschau ruft alle Paar-URLs parallel per `Promise.all` ab und cached jede unabhängig.
- 📍 **Beliebige gängige Standortformate einfügen** – aus Google Maps kopierte Koordinaten (`52.535196, 13.553524`), Maps-URLs (`@lat,lon`, `!3d/!4d`, `?q=`), Grad/Minuten/Sekunden und N/S/E/W-Schreibweise werden automatisch in Breiten- und Längengrad übernommen.
- 🕶 Automatischer Dark-/Light-Mode, responsiv fürs Smartphone.
- 📋 „In Zwischenablage kopieren" und „Als `irradiance_forge.yaml` herunterladen".
- ☕ Unterstütze IrradianceForge auf [Ko-fi](https://ko-fi.com).

### Einbau in Home Assistant

1. Standort, Systemverluste und Modulfelder auf der Seite ausfüllen, **YAML generieren** klicken.
2. In der `configuration.yaml` Pakete aktivieren:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. Die Datei als `config/packages/irradiance_forge.yaml` speichern (Endung `.yaml`, nicht `.yml`). Unter Home Assistant OS installierst du `File editor` oder `Studio Code Server` über **Einstellungen → Apps → App Store**; `File editor` zeigt `/config` als `/homeassistant` an – beide Pfade meinen denselben Ordner, lege also kein verschachteltes `/homeassistant/config/packages/` an.
4. Die Konfiguration unter **Einstellungen → Werkzeuge → YAML** prüfen und Home Assistant anschließend unter **Einstellungen → System → Neustart** vollständig neu starten. Ein vollständiger Neustart ist erforderlich, wenn `homeassistant: packages:` erstmals ergänzt wird oder neue `rest:`-Sensoren hinzukommen – ein reines Neuladen der YAML-Konfiguration genügt dann nicht.
5. Nach `irradiance_forge` filtern unter **Einstellungen → Werkzeuge → Zustände**: Dort erscheinen 5 Template-Sensoren plus 1 Raw-Sensor `sensor.irradiance_forge_raw_<n>` je eindeutigem (Neigung, Azimut)-Paar. Nutze das eingebaute Feld **Filter entities** („Entitäten filtern“) statt `Ctrl+F` im Browser, da die Zustände-Tabelle virtualisiert ist; alternativ öffnet `c` die Schnellleiste.

### Datenquelle & Attribution

Wetter- und Strahlungsdaten von [Open-Meteo.com](https://open-meteo.com)
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

**Haftungsausschluss:** Alle Werte sind unverbindliche Prognosen auf Basis von
Wettermodellen – keine Garantie, keine Haftung für wirtschaftliche oder
technische Entscheidungen.

## License

[MIT](LICENSE) © 2026 IrradianceForge contributors

## Buy me coffee

[![Support me on Ko-fi](https://shields.io)](https://ko-fi.com)
