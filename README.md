# Predictor de Tiempo de Viaje en Taxi — NYC 2011

**Pipeline de Big Data con arquitectura Medallion y modelo de Machine Learning para predecir la duración de viajes en taxi de Nueva York.**

---

## Equipo

| Nombre | 
|--------|
| Valentina Guerrero Villa |
| María José Acevedo Amante |

---

## Descripción del Proyecto

Este proyecto implementa un pipeline completo de procesamiento de datos a gran escala utilizando **Apache Spark** en **Databricks**, siguiendo la **arquitectura Medallion** (Bronze → Silver → Gold). A partir de más de **15 millones de registros** de viajes en taxi de Nueva York, se entrena un modelo de Machine Learning capaz de **predecir el tiempo estimado de duración de un viaje** en minutos, el cual queda expuesto como un endpoint REST consumible desde cualquier cliente como Postman.

---

## Arquitectura

```
Datos crudos (CSV)
       │
       ▼
 ┌─────────────┐
 │   BRONZE    │  Ingesta raw sin transformaciones
 │ 16,066,350  │  Fuente: /databricks-datasets/nyctaxi/
 │    filas    │
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │   SILVER    │  Limpieza, filtros y enriquecimiento
 │ 15,506,359  │  Nuevas columnas: duración, hora, turno, etc.
 │    filas    │
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │    GOLD     │  Tabla lista para el modelo de ML
 │  Features   │  trip_distance, pickup_hour, time_of_day...
 │  + Target   │  → trip_duration_min
 └──────┬──────┘
        │
        ▼
 ┌─────────────┐
 │    MODEL    │  Decision Tree Regressor (MLflow)
 │  RMSE: 4.84 │  Registrado en Unity Catalog
 │  R²: 0.69   │  Endpoint REST activo
 └─────────────┘
```

---

## Estructura del Proyecto

```
Final Grandes Volumenes de Datos/
├── 01_bronze.ipynb   → Ingesta de datos crudos
├── 02_silver.ipynb   → Limpieza y transformación
├── 03_gold.ipynb     → Preparación para ML
└── 04_train.ipynb    → Entrenamiento y registro del modelo
```

El pipeline completo está orquestado mediante un **Job en Databricks** que ejecuta los notebooks en secuencia de forma automatizada.

---

## Tecnologías Utilizadas

| Tecnología | Uso |
|-----------|-----|
| Apache Spark (PySpark) | Procesamiento distribuido de datos |
| Databricks | Plataforma de ejecución y orquestación |
| Delta Lake / Unity Catalog | Almacenamiento y gobierno de datos |
| MLflow | Registro y versionado del modelo |
| Databricks Model Serving | Exposición del modelo como API REST |
| Arquitectura Medallion | Organización del pipeline ETL |

---

## Dataset

- **Fuente:** NYC Yellow Taxi Trip Data (Databricks Datasets)
- **Archivo:** `yellow_tripdata_2011-03.csv.gz`
- **Registros originales:** 16,066,350
- **Registros limpios (Silver):** 15,506,359
- **Catálogo:** `big_data_final.taxi`

---

## Transformaciones Silver

A partir de los datos crudos de Bronze, se aplicaron las siguientes limpiezas:

- Eliminación de nulos en columnas críticas (`fare_amount`, `trip_distance`, etc.)
- Filtro de valores imposibles: tarifas negativas, distancias mayores a 200 millas, más de 6 pasajeros
- Estandarización de columnas de texto (`vendor_id`, `payment_type`)
- Filtro de duración entre 1 y 240 minutos

Y se generaron columnas derivadas:

| Columna nueva | Descripción |
|--------------|-------------|
| `trip_duration_min` | Duración del viaje en minutos |
| `pickup_hour` | Hora de inicio del viaje (0–23) |
| `pickup_dayofweek` | Día de la semana |
| `time_of_day` | Turno: Morning / Afternoon / Evening / Night |
| `fare_per_mile` | Costo por milla recorrida |
| `has_tip` | Indicador booleano de propina |

---

## Modelo de Machine Learning

| Parámetro | Valor |
|----------|-------|
| Algoritmo | Decision Tree Regressor |
| Variable objetivo | `trip_duration_min` |
| Features | `trip_distance`, `pickup_hour`, `pickup_dayofweek`, `time_of_day`, `passenger_count`, `vendor_id`, `rate_code` |
| RMSE | 4.84 minutos |
| R² | 0.6921 |
| Registrado en | `big_data_final.taxi.taxi_duration_predictor` |

---

## Uso de la API

El modelo está desplegado como endpoint REST en Databricks Model Serving.

**Endpoint:**
```
POST https://dbc-f6ddb73c-e2f8.cloud.databricks.com/serving-endpoints/big_data_final/invocations
```

**Headers:**
```
Content-Type: application/json
Authorization: Bearer <DATABRICKS_TOKEN>
```

**Body (ejemplo):**
```json
{
  "dataframe_records": [
    {
      "trip_duration_min": 0,
      "trip_distance": 2.5,
      "pickup_hour": 14,
      "pickup_dayofweek": 3,
      "time_of_day": "Afternoon",
      "passenger_count": 1,
      "vendor_id": "CMT",
      "rate_code": "1"
    }
  ]
}
```

**Respuesta:**
```json
{
  "predictions": [15.49621936857363]
}
```

> El campo `trip_duration_min` se incluye en el body con valor `0` por requerimiento del schema del modelo; el modelo lo ignora y entrega su propia predicción.

---

## Resultados Exploratorios

| Turno del día | Viajes | Duración promedio |
|--------------|--------|-------------------|
| Afternoon | 4,450,246 | 12.7 min |
| Morning | 3,810,817 | 11.85 min |
| Evening | 3,785,663 | 11.67 min |
| Night | 3,459,633 | 11.59 min |

---

## Cómo ejecutar el proyecto

1. Importar los notebooks a un Workspace de Databricks
2. Crear el catálogo `big_data_final` en Unity Catalog
3. Ejecutar los notebooks en orden: `01_bronze` → `02_silver` → `03_gold` → `04_train`
4. O bien, ejecutar el **Job** configurado en Databricks que los corre de forma automática en secuencia
5. Activar el **Serving Endpoint** desde la sección *Model Serving* de Databricks
6. Consumir el endpoint desde Postman o cualquier cliente HTTP

---

*Proyecto desarrollado para la materia de Grandes Volúmenes de Datos — 2025*
