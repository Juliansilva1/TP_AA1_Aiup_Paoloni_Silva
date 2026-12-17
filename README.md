# Trabajos Prácticos — Aprendizaje Automático 1

Tecnicatura en Inteligencia Artificial
Facultad de Ciencias Exactas, Ingeniería y Agrimensura — Universidad Nacional de Rosario

## Integrantes

- Aiup, Agustín
- Paoloni, Franco
- Silva, Julián

## Contenido

| | Trabajo | Notebook |
|---|---|---|
| **TP 1** | Regresión: predicción de precios de viviendas | [`TP_1/TP-regresion-AA1.ipynb`](TP_1/TP-regresion-AA1.ipynb) |
| **TP 2 (v1)** | Clasificación: predicción de lluvia en Australia | [`TP_2/TP-clasificacion-AA1.ipynb`](TP_2/TP-clasificacion-AA1.ipynb) |
| **TP 2 (v2)** | Clasificación: predicción de lluvia en Australia (correcciones post-entrega) | [`TP_2/TP-clasificacion-AA1-v2.ipynb`](TP_2/TP-clasificacion-AA1-v2.ipynb) |

## Cambios en TP 2 — Versión 2

A partir de las observaciones recibidas tras la primera entrega de TP 2, se creó [`TP_2/TP-clasificacion-AA1-v2.ipynb`](TP_2/TP-clasificacion-AA1-v2.ipynb) (resaltando las correcciones en **recuadro azul** y los puntos ya contemplados desde la v1 en **recuadro verde**):

- **Prevención de Data Leakage (`RainfallTomorrow`):** se resaltó explícitamente que ya se eliminaba antes del split y del entrenamiento.
- **Variables ordinales en octas (`Cloud9am`, `Cloud3pm`):** redefinidas como variables discretas ordinales (`0`–`8`), con sección propia de análisis (descriptivas y distribución por `RainTomorrow`) y justificación meteorológica del reemplazo de `9.0` ("cielo oscurecido") por `NaN`.
- **Mejoras en EDA:** histogramas superpuestos por `RainTomorrow` (densidad por clase), escala `symlog` en boxplots de variables con asimetría extrema (`Rainfall`, `Evaporation`, `RainfallTomorrow`) y estadísticas descriptivas para variables categóricas.
- **Validación temporal y estaciones (`Location`):** verificación explícita de rangos de fecha y presencia de las 49 estaciones en Train, Validación y Test, más `TimeSeriesSplit` construido sobre **fechas únicas** en la Sección 4 para evitar partir un mismo día entre pliegues.
- **Imputación jerárquica de faltantes:** reemplazo de la mediana global por `ImputadorJerarquico` (`Location` + `Month` → `Month` → global, ajustado solo con train e integrado al `Pipeline`), con comparación de desvíos estándar y distribuciones post-imputación (Figura 5b) para `Sunshine`, `Evaporation`, `Cloud9am` y `Cloud3pm`.
- **AutoML (PyCaret) temporal:** configuración de `fold_strategy='timeseries'` e inyección explícita del split temporal y los mismos 5 pliegues por fechas únicas de la Sección 4 (evitando el K-Fold aleatorio de PyCaret 4.0.0a8).
- **MLOps:** actualización del pipeline exportado con `ImputadorJerarquico`, guardado en `docker_v2/` sin sobrescribir la v1.

## Estructura del repositorio

```
TP_AA1_Aiup_Paoloni_Silva/
├── TP_1/
│   ├── TP-regresion-AA1.ipynb          # notebook TP de regresión
│   └── TP-regresion-AA1-v2.ipynb       # notebook TP de regresión v2
├── TP_2/
│   ├── TP-clasificacion-AA1.ipynb      # notebook TP de clasificación (v1)
│   └── TP-clasificacion-AA1-v2.ipynb   # notebook TP de clasificación (v2)
├── data/
│   ├── house-prices-tp.csv             # conjunto de datos regresión
│   └── weatherAUS_2026C2.csv           # conjunto de datos clasificación
├── docker/                             # artefactos MLOps de TP 2 (v1)
├── docker_v2/                          # artefactos MLOps de TP 2 (v2, generado al ejecutar)
├── docs/
│   ├── TP_AA1_TP_Regresion.pdf         # consigna TP regresión
│   └── TP_AA1_TP_Clasificacion.pdf     # consigna TP clasificación
└── requirements.txt                    # dependencias
```

## Cómo ejecutar

Desarrollado sobre Python 3.14.

```bash
python -m venv .venv
.venv\Scripts\activate          # en Linux o macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Los notebooks leen el conjunto de datos con una ruta relativa (`../data/`), de modo que deben ejecutarse **desde su propia carpeta** (`TP_1/`, `TP_2/`).
