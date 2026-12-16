# EDA de datos masivos con Apache Spark: Petrobras 3W

Actividad 3 – Introducción al Big Data (Fundación Universitaria San Mateo)
Autor: Yoander Frank Madera Florez · Diciembre de 2026

## Objetivo

Analizar con Apache Spark millones de lecturas reales de sensores de pozos de petróleo para identificar cómo cambian la presión y la temperatura cuando ocurren eventos que interrumpen el flujo (hidratos, slugging e inestabilidad), presentar los resultados en un tablero interactivo y reflexionar sobre el manejo ético de estos datos en el sector midstream.

## Dataset

3W Dataset (Petrobras), licencia CC BY 4.0: https://github.com/petrobras/3W

- Clases usadas: 0 (normal), 3 (slugging severo), 4 (inestabilidad de flujo) y 8 (hidrato en línea), solo instancias reales (`WELL-*`).
- 21.341.253 lecturas originales de 19 pozos; 16.326.165 lecturas tras la limpieza.
- Cita: R. E. Vaz Vargas et al., "3W Dataset 2.0.0", *Scientific Data* 13, 949 (2026). doi: 10.1038/s41597-026-07225-z

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `notebooks/` | Notebooks de Google Colab con PySpark (01 a 04) |
| `data/processed/` | Tablas agregadas (zona oro) para Power BI |
| `figures/` | Gráficos del informe y capturas del dashboard |
| `dashboard/` | Tablero de Power BI (`dashboard_3w.pbix`) |
| `report/` | Informe final en PDF (formato IEEE) |

## Cómo ejecutar

1. Abrir los notebooks en Google Colab, en este orden:
   - `01_carga_3w.ipynb`: descarga las clases 0, 3, 4 y 8 con `git sparse-checkout` y las convierte con PyArrow (zona bronce).
   - `02_limpieza_3w.ipynb`: duplicados, nulos y transformaciones con Spark; guarda la zona plata en Google Drive.
   - `03_eda_3w.ipynb`: estadística descriptiva, correlaciones y anomalías (z-score por pozo e IQR).
   - `04_visualizacion_3w.ipynb`: figuras y exportación de los CSV de `data/processed/`.
2. Los notebooks 03 y 04 leen la zona plata desde `MyDrive/bigdata_3w/plata`, así que primero hay que ejecutar el 02.
3. La limpieza tarda unos 30 minutos en Colab gratuito.

## Dashboard

Abrir `dashboard/dashboard_3w.pbix` con Power BI Desktop. Tiene tres páginas:

- **Resumen:** indicadores, lecturas por evento y temperatura media, con filtros por pozo, evento y hora.
- **Serie temporal:** temperatura y presión medias por hora, filtrables por pozo y evento.
- **Correlaciones:** matriz de Pearson entre sensores.

## Informe

`report/informe_actividad3.pdf`

## Uso de IA

Se usó un asistente de IA como tutor para orientar el código de PySpark, la construcción del tablero y la estructura del informe. La ejecución, el análisis y la reflexión ética fueron realizados y revisados por el autor.


## Trabajo final: clasificación de eventos con Spark MLlib

**Pregunta:** ¿pueden las variables de presión y temperatura distinguir automáticamente entre operación normal, slugging severo, inestabilidad de flujo e hidrato en pozos que el modelo no vio durante el entrenamiento?

- `05_features_3w.ipynb`: núcleo de 3 sensores (P-TPT, T-TPT, P-MON-CKP) y ventanas de 5 minutos por pozo y evento (zona oro: 28.283 ventanas en `MyDrive/bigdata_3w/oro`).
- `06_modelado_3w.ipynb`: EDA dirigido, Regresión Logística y Random Forest en Spark MLlib, con prueba en pozos no vistos (WELL-00001 y WELL-00025) y dos iteraciones de variables.
- Resultado: el mejor modelo (Regresión Logística, iteración 2) obtuvo un F1 macro de 0,569. El hidrato se detecta con F1 0,999, la inestabilidad de forma moderada y el slugging no se generaliza. Detalle en `data/processed/resultados_modelos.csv`.
- Documento del proceso y los ajustes del módulo: `report/final/trabajo_final.pdf`