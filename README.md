# Hojas y Floración en Maíz

> 🇬🇧 **English version:** [README.en.md](README.en.md)

App web para estimar el **número total de hojas**, la **fecha de floración**, la **madurez fisiológica**, la **cosecha** y el **riesgo de heladas** de un híbrido de maíz, para la campaña en curso, a partir de datos de temperatura y el submodelo fenológico de CERES-Maize (Kiniry).

🌱 **App en vivo:** https://facundocurin.github.io/maiz-fenologia/
🌐 **Idiomas:** español · inglés (selector ES/EN en la esquina superior derecha)

## Qué hace

- Toma la temperatura de **NASA POWER** para el punto (lat/lon) que elijas.
- Corre el submodelo de número de hojas de **CERES-Maize (Kiniry)**: tiempo térmico diario, fase juvenil, fase inductiva por fotoperíodo y fijación del número total de hojas en iniciación de panoja. La floración se estima como fin de crecimiento foliar (VT–R1).
- Para la campaña en curso combina:
  - **Datos observados** de este año (los días ya transcurridos).
  - **Estimación del futuro**, por uno de dos métodos:
    - **Pronóstico estacional CFSv2** (Open-Meteo, 50 miembros de ensamble).
    - **Análogo ENSO**: promedio de los años históricos de la fase elegida (Niño / Niña / Neutral), clasificados por el índice ONI NDJ (NOAA CPC, umbral ±0,5 °C).
- Modela **llenado de grano R1→R6** (tiempo térmico base 0 °C) y **secado post-madurez** con el modelo de Chazarreta et al. (2023).
- Calcula la **probabilidad diaria de helada** por día del año a partir de los ~20 años de NASA POWER descargados, con dos umbrales (**≤3 °C** meteorológica y **≤0 °C** agronómica fuerte), y marca sobre la curva los hitos del ciclo (siembra, emergencia, floración, MF, cosecha) para ver de un vistazo si alguno cae en zona de riesgo.
- Devuelve número de hojas, fecha de floración, días a floración, °Cd, humedad del grano, probabilidades de helada y rangos de incertidumbre, con gráficos de: aparición de hojas y etapas, temperatura de la campaña (observado vs estimado), secado del grano, dispersión del ensamble/años análogos, climatología del sitio y probabilidad de heladas.
- Un deslizador de **escenario de calentamiento** (±°C) permite explorar un clima más cálido.

## Cómo funciona por dentro

`index.html` es una app autónoma (HTML + JavaScript, **sin backend ni claves**). Las APIs se consultan directamente desde el navegador (tienen CORS habilitado):

- **NASA POWER** — temperatura y radiación diarias (histórico y observado reciente).
- **Open-Meteo Seasonal Forecast** — pronóstico estacional del modelo NOAA CFSv2.

El índice ONI para la clasificación ENSO está embebido en el código (NOAA no lo sirve en vivo por CORS). La interfaz está en español e inglés (diccionario i18n embebido, la elección se guarda en `localStorage`).

## Actualizar la web

Editá `index.html` y subí los cambios:

```bash
git add index.html && git commit -m "Describí el cambio" && git push
```

GitHub Pages republica solo en ~1 minuto.

## Licencia

[MIT](LICENSE) © Facundo Curin. Podés usar, copiar, modificar y redistribuir el código libremente; se agradece citar el repositorio.

## Fuentes

- Jones, C.A. & Kiniry, J.R. (1986). *CERES-Maize: A Simulation Model of Maize Growth and Development.*
- DSSAT-CSM, `Plant/CERES-Maize/MZ_PHENOL.for` (submodelo de número de hojas).
- Chazarreta, Y.D., et al. (2023). *Modeling grain water concentration dynamics after physiological maturity in maize.* Field Crops Research.
- NASA POWER (https://power.larc.nasa.gov/).
- Open-Meteo Seasonal Forecast (https://open-meteo.com/).
- NOAA CPC — Oceanic Niño Index (ONI).
