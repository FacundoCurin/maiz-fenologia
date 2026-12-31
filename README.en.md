# Corn Leaves and Silking

> 🇪🇸 **Versión en español:** [README.md](README.md)

Web app to estimate the **total leaf number**, **silking date**, **physiological maturity**, **harvest date** and **frost risk** of a corn hybrid for the current season, using temperature data and the CERES-Maize (Kiniry) phenology sub-model.

🌱 **Live app:** https://facundocurin.github.io/maiz-fenologia/
🌐 **Languages:** Spanish · English (ES/EN switch in the top-right corner)

## What it does

- Pulls temperature from **NASA POWER** for the lat/lon you choose.
- Runs the **CERES-Maize (Kiniry)** leaf-number sub-model: daily thermal time, juvenile phase, photoperiod-controlled inductive phase, and total leaf number fixed at tassel initiation. Silking is estimated as the end of leaf growth (VT–R1).
- For the current season it combines:
  - **Observed data** from this year (the days already past).
  - **Estimate for the future days**, via one of two methods:
    - **CFSv2 seasonal forecast** (Open-Meteo, 50 ensemble members).
    - **ENSO analog**: average of historical years in the chosen phase (Niño / Niña / Neutral), classified by the NDJ ONI index (NOAA CPC, ±0.5 °C threshold).
- Models **grain fill R1→R6** (thermal time with base 0 °C) and **post-maturity dry-down** with the Chazarreta et al. (2023) model.
- Computes the **daily frost probability** by day of year from the ~20 downloaded NASA POWER years, at two thresholds (**≤3 °C** meteorological frost and **≤0 °C** hard agronomic frost), and overlays on the curve the crop milestones (sowing, emergence, silking, PM, harvest) so you can tell at a glance whether any of them falls inside the risk window.
- Returns leaf number, silking date, days to silking, °Cd, grain moisture, frost probabilities and uncertainty ranges, with charts of: leaf appearance and stages, season temperature (observed vs estimated), grain dry-down, ensemble/analog-years dispersion, site climatology and frost probability.
- A **warming-scenario** slider (±°C) lets you explore a warmer climate.

## How it works under the hood

`index.html` is a standalone app (HTML + JavaScript, **no backend, no API keys**). All APIs are called directly from the browser (CORS-enabled):

- **NASA POWER** — daily temperature and radiation (historical and recent observed).
- **Open-Meteo Seasonal Forecast** — NOAA CFSv2 seasonal forecast.

The ONI index for ENSO classification is embedded in the source (NOAA does not serve it live over CORS). The UI is available in Spanish and English (embedded i18n dictionary; the choice is persisted in `localStorage`).

## Updating the site

Edit `index.html` and push:

```bash
git add index.html && git commit -m "Describe the change" && git push
```

GitHub Pages republishes in ~1 minute.

## License

[MIT](LICENSE) © Facundo Curin. Free to use, copy, modify and redistribute; a citation of the repository is appreciated.

## Sources

- Jones, C.A. & Kiniry, J.R. (1986). *CERES-Maize: A Simulation Model of Maize Growth and Development.*
- DSSAT-CSM, `Plant/CERES-Maize/MZ_PHENOL.for` (leaf-number sub-model).
- Chazarreta, Y.D., et al. (2023). *Modeling grain water concentration dynamics after physiological maturity in maize.* Field Crops Research.
- NASA POWER (https://power.larc.nasa.gov/).
- Open-Meteo Seasonal Forecast (https://open-meteo.com/).
- NOAA CPC — Oceanic Niño Index (ONI).
