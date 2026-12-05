# Conjuntos de datos públicos | Public datasets

[Español](#español) · [English](#english)

## Español

El catálogo reúne las cifras y fuentes ya publicadas por AQUABOT Max Ecosystem. Para las 12 lagunas de Guerrero se usa una sola edición del informe satelital, la del 4 de diciembre de 2026. Cada fila conserva la fecha de observación de su laguna cuando el informe la muestra. [Informe fuente en PDF](../../evidence/environmental-reports/2026/12/informe_satelital_12_lagunas_20261204_081720_es.pdf) · [Tabla en CSV](lagunas-2026-12-04.csv) · [Archivo de informes](../../evidence/environmental-reports/README.md)

### Tipos de datos y ejes

| Conjunto | Tipo y unidad | Eje X | Eje Y |
|---|---|---|---|
| Temperatura superficial de las lagunas | Numérico continuo, °C. Media y percentil 95 (P95) espaciales por laguna | Temperatura (°C) | Laguna (categoría nominal) |
| Capacidad estimada de saturación de oxígeno | Numérico continuo, mg/L. Estimación de capacidad de saturación | Capacidad estimada (mg/L) | Laguna |
| Nivel relativo del agua | Percentil numérico continuo de 0 a 100 y clase ordinal. La referencia insuficiente se registra aparte | Percentil relativo en el gráfico de puntos. Frecuencia en el gráfico de barras | Laguna en el gráfico de puntos. Clase de nivel en el de barras |
| NDWI de Tres Palos | Índice numérico continuo sin unidad, serie por fecha de observación | Fecha de observación | NDWI. [Serie y resumen públicos](../platform-modules/satellite-monitoring/README.md#6-reference-ndwi-observations--observaciones-ndwi-de-referencia) |
| Lecturas fisicoquímicas de referencia | Variables numéricas continuas con unidades propias. El registro incluye fecha, variable y valor | Fecha y hora para cada variable | Valor en su propia unidad. [Gráfica temporal y lecturas publicadas](../platform-modules/physicochemical-monitoring/README.md) |
| Inventario geográfico de lagunas | Nombre nominal y geometría espacial | Longitud o coordenada este, según la proyección | Latitud o coordenada norte. [Inventario y mapa público](../platform-modules/guerrero-lagoons/README.md) |

![Tres gráficos de puntos por laguna para temperatura media y P95, capacidad estimada de oxígeno y percentil de nivel relativo. Un gráfico de barras muestra la frecuencia de cada clase del nivel.](ejes-lagunas-2026-12-04.png)

### Estadística descriptiva

| Variable | Con dato | Sin valor numérico | Mínimo | Media | Mediana | Máximo | Desv. estándar poblacional |
|---|---:|---:|---:|---:|---:|---:|---:|
| Temperatura media por laguna (°C) | 9 | 3 | 29.03 | 32.67 | 32.97 | 36.09 | 1.74 |
| P95 térmico por laguna (°C) | 9 | 3 | 30.24 | 33.61 | 33.72 | 36.92 | 1.68 |
| Capacidad estimada de saturación de oxígeno (mg/L) | 9 | 3 | 6.83 | 7.23 | 7.19 | 7.69 | 0.21 |
| Percentil del nivel relativo (0–100) | 11 | 1 | 40.9 | 74.3 | 76.6 | 97.9 | 16.9 |

- **Clase de nivel relativo.** 4 de 12 en el intervalo habitual, 5 en nivel alto, 2 en nivel muy alto y 1 con referencia histórica insuficiente. La clase más frecuente fue **alto**. La calidad térmica de la edición se distribuye en 8 registros utilizables, 1 con precaución y 3 sin observación.
- **NDWI de Tres Palos, 26 de octubre–10 de noviembre de 2026.** 5 observaciones. Mínimo 0.158, media 0.209, mediana 0.219, máximo 0.267 y desviación estándar publicada 0.038. [Resumen original de la plataforma](../platform-modules/satellite-monitoring/README.md#6-reference-ndwi-observations--observaciones-ndwi-de-referencia)
- **Lecturas fisicoquímicas de referencia, 19 de noviembre de 2026 a las 18:00.** La documentación muestra un valor para cada una de seis variables en ese momento y dos variables sin lectura válida. Con una lectura por variable se publica el valor de referencia, y la dispersión temporal requiere más observaciones. [Valores y unidades](../platform-modules/physicochemical-monitoring/README.md#reference-readings--lecturas-de-referencia)
- **Inventario geográfico de Guerrero.** 12 lagunas identificadas por nombre. El conteo describe la cobertura del inventario. [Listado de lagunas](../platform-modules/guerrero-lagoons/README.md#3-lagoon-inventory--inventario-de-lagunas)

La tabla de la edición del 4 de diciembre pondera por igual a cada laguna con valor numérico. Incluye la observación térmica marcada «con precaución» y deja vacíos los datos ausentes. Las fechas varían entre lagunas y entre variables. El P95 térmico es un resumen espacial dentro de cada laguna. La capacidad de saturación es una estimación de referencia y el oxígeno disuelto tiene su propia lectura. El nivel relativo se expresa frente a la referencia histórica de cada laguna. [Notas del informe](../../evidence/environmental-reports/2026/12/informe_satelital_12_lagunas_20261204_081720_es.pdf)

Para consultar las demás fuentes de observación satelital, el inventario de fuentes enlaza la documentación ya publicada sobre precipitación, temperatura marina, radares y productos ópticos. Las cifras de esta página corresponden a los registros de las tablas y referencias indicadas. [Fuentes de datos observacionales](../TECHNOLOGY_STACK_AND_DATA_SOURCES.md) · [Evidencias satelitales](../../evidence/satellite-observations/README.md)

## English

This catalog brings together figures and sources already published by AQUABOT Max Ecosystem. The cross-lagoon summary uses the December 4, 2026 satellite report for the 12 lagoons of Guerrero. Each row preserves the observation date when the report provides it. [Source PDF in English](../../evidence/environmental-reports/2026/12/informe_satelital_12_lagunas_20261204_081720_en.pdf) · [CSV table](lagunas-2026-12-04.csv) · [Report archive](../../evidence/environmental-reports/README.md)

### Data types and axes

| Dataset | Type and unit | X axis | Y axis |
|---|---|---|---|
| Lagoon surface temperature | Continuous numeric, °C. Spatial mean and 95th percentile (P95) for each lagoon | Temperature (°C) | Lagoon (nominal category) |
| Estimated oxygen saturation capacity | Continuous numeric, mg/L. Estimated saturation capacity | Estimated capacity (mg/L) | Lagoon |
| Relative water level | Continuous percentile from 0 to 100 and ordinal class. Insufficient baselines are recorded separately | Relative percentile in the dot plot. Count in the bar chart | Lagoon in the dot plot. Level class in the bar chart |
| Tres Palos NDWI | Continuous, unitless index by observation date | Observation date | NDWI. [Public series and summary](../platform-modules/satellite-monitoring/README.md#6-reference-ndwi-observations--observaciones-ndwi-de-referencia) |
| Reference physicochemical readings | Continuous numeric variables in their respective units, with timestamps and values | Date and time for each variable | Value in its own unit. [Public time chart and readings](../platform-modules/physicochemical-monitoring/README.md) |
| Lagoon geographic inventory | Nominal name and spatial geometry | Longitude or easting, depending on the projection | Latitude or northing. [Public inventory and map](../platform-modules/guerrero-lagoons/README.md) |

### Descriptive statistics

| Variable | Available | Missing numeric values | Minimum | Mean | Median | Maximum | Population standard deviation |
|---|---:|---:|---:|---:|---:|---:|---:|
| Mean temperature by lagoon (°C) | 9 | 3 | 29.03 | 32.67 | 32.97 | 36.09 | 1.74 |
| Temperature P95 by lagoon (°C) | 9 | 3 | 30.24 | 33.61 | 33.72 | 36.92 | 1.68 |
| Estimated oxygen saturation capacity (mg/L) | 9 | 3 | 6.83 | 7.23 | 7.19 | 7.69 | 0.21 |
| Relative water-level percentile (0–100) | 11 | 1 | 40.9 | 74.3 | 76.6 | 97.9 | 16.9 |

- **Relative water-level class.** 4 of 12 in the usual range, 5 high, 2 very high and 1 with an insufficient historical baseline. **High** was the most frequent class. Thermal quality was usable for 8 lagoons, flagged for caution for 1 and unavailable for 3.
- **Tres Palos NDWI, October 26–November 10, 2026.** 5 observations. Minimum 0.158, mean 0.209, median 0.219, maximum 0.267 and reported standard deviation 0.038. [Original platform summary](../platform-modules/satellite-monitoring/README.md#6-reference-ndwi-observations--observaciones-ndwi-de-referencia)
- **Reference physicochemical readings, November 19, 2026 at 18:00.** The documentation shows one value for each of six variables at that time and two variables without valid readings. The reference values describe that timestamp. Temporal variability requires more observations. [Values and units](../platform-modules/physicochemical-monitoring/README.md#reference-readings--lecturas-de-referencia)
- **Guerrero geographic inventory.** 12 lagoons identified by name. The count describes the coverage of the inventory. [Lagoon list](../platform-modules/guerrero-lagoons/README.md#3-lagoon-inventory--inventario-de-lagunas)

The December 4 table weights each lagoon with a numeric value equally, includes the thermal observation flagged for caution and leaves missing values blank. Observation dates vary across lagoons and variables. Thermal P95 is a spatial summary within each lagoon. The oxygen saturation estimate and the dissolved-oxygen reading are distinct variables. Relative level uses the historical baseline of each lagoon. [Report notes](../../evidence/environmental-reports/2026/12/informe_satelital_12_lagunas_20261204_081720_en.pdf)

The source inventory links to the published documentation for rainfall, marine surface temperature, radar and optical products. The figures on this page cover the tables and reference observations linked above. [Observation data sources](../TECHNOLOGY_STACK_AND_DATA_SOURCES.md) · [Satellite evidence](../../evidence/satellite-observations/README.md)
