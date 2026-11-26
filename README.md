# Lince ibérico y quebrantahuesos en España

Análisis de la evolución de dos especies amenazadas de la península ibérica, el **lince ibérico**
(*Lynx pardinus*) y el **quebrantahuesos** (*Gypaetus barbatus*), a partir de datos abiertos de
avistamientos, clima y espacios protegidos.

Proyecto en equipo de 4 personas de la asignatura **Proyecto II** del Grado en Ciencia de Datos (UPV), 2026.
Repositorio original: [MikoOwO/proyii-lince-quebrantahuesos](https://github.com/MikoOwO/proyii-lince-quebrantahuesos).

**[Ver el informe completo con mapas interactivos](https://cheremisinovaleksei.github.io/proyii-lince-quebrantahuesos/)**

## Resultados principales

- Los avistamientos de las dos especies aumentan en el periodo 1990–2024. El lince se concentra en el sur
  (Andalucía) y el quebrantahuesos en las montañas del norte, sobre todo en los Pirineos.
- El año 2007 tenía un pico anómalo de avistamientos del lince que reflejaba un sesgo de observación, no
  un aumento real de la población, así que se excluyó del análisis.
- Hasta 2017 el lince se veía sobre todo dentro de espacios protegidos; desde 2018 aumentan los
  avistamientos fuera de ellos.
- La correlación de Pearson y la regresión lineal **no muestran una relación significativa** entre el
  porcentaje de área protegida de una zona y el número de avistamientos: la protección por sí sola no
  explica la distribución de las especies.
- El lince es más activo en otoño e invierno y el quebrantahuesos en primavera y verano.

![Avistamientos del lince ibérico por año](images/lince_avistamientos_por_ano.png)

![Zonas del quebrantahuesos obtenidas con DBSCAN](images/zonas_dbscan_quebrantahuesos.png)

![Crecimiento de avistamientos del quebrantahuesos dentro y fuera de zonas protegidas](images/quebrantahuesos_protegida_vs_no.png)

## Objetivos

| Objetivo | Pregunta | Datos |
|---|---|---|
| 1 | ¿Cómo han evolucionado los avistamientos en el tiempo y en el espacio? | GBIF |
| 2 | ¿Influyen los espacios protegidos en la presencia de las especies? | GBIF, espacios protegidos |
| 3 | ¿Qué variables climáticas influyen en los avistamientos? | API de Open-Meteo |
| 4 | ¿Cómo ha cambiado la cadena alimentaria (presas y carroña)? | GBIF |
| 5 | ¿Qué factores (humanos, climáticos, biológicos) influyen más en conjunto? | Resultados anteriores |

## Mi contribución

- **Limpieza de datos** (`limpieza.R`): filtrado por especie y país, selección de variables, registros
  sin coordenadas o sin fecha y eliminación de duplicados.
- **Objetivo 1:** series temporales y mapas por año; detección y corrección del pico anómalo de 2007.
- **Objetivo 2:** clasificación de avistamientos dentro y fuera de espacios protegidos (uniones
  espaciales con `sf`), zonas homogéneas con DBSCAN, porcentaje de área protegida por zona, correlación
  de Pearson y regresión lineal (con transformación logarítmica por las grandes diferencias entre zonas).

## Datos

- Avistamientos: [GBIF](https://www.gbif.org/), descargas del 4 de marzo de 2026
  ([lince](https://doi.org/10.15468/dl.tgajha), [quebrantahuesos](https://doi.org/10.15468/dl.tkzqkc)).
- Clima diario 2008–2024: [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api).
- Espacios protegidos: polígonos de áreas protegidas de España (no incluidos en el repositorio por su tamaño).

Nota: las coordenadas exactas de especies en peligro suelen estar protegidas para evitar la caza furtiva,
así que la precisión espacial de los datos es limitada.

## Tecnologías

R, R Markdown, dplyr, tidyr, ggplot2, sf, leaflet, plotly, dbscan, httr/jsonlite (API), lubridate
