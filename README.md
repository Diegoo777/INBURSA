# Análisis Bursátil y Predictivo — Banco del Bajío (`BBAJIOO.MX`)

Proyecto de análisis financiero y modelado cuantitativo sobre las acciones de **Banco del Bajío, S.A., Institución de Banca Múltiple (`BBAJIOO.MX`)** en la Bolsa Mexicana de Valores, utilizando datos históricos (5 años) y fundamentales descargados desde **Yahoo Finance** (`yfinance`), junto con indicadores de contexto del **S&P/BMV IPC (`^MXX`)** y el tipo de cambio **`USDMXN=X`**.

## Metodologías utilizadas

- **Análisis Exploratorio y Datos Fundamentales:** Estadísticas descriptivas, medias móviles (`SMA 20/50`), RSI (14 días), volumen relativo y múltiplos de valuación (`P/E`, `P/B`, `ROE`, `ROA`, `Dividend Yield`, `Beta`).
- **Modelo Logit (`statsmodels`):** Regresión logística binaria para estimar la probabilidad de rendimiento positivo al día siguiente ($R_{t+1} > 0$), incluyendo *Odds Ratios* y efectos marginales promedio.
- **Modelo Probit (`statsmodels`):** Modelo de elección binaria con función de enlace normal acumulada y comparación mediante criterios `AIC`, `BIC` y `Pseudo R²`.
- **Red Neuronal Artificial — MLP (`TensorFlow / Keras`):** Perceptrón Multicapa (`32 → 16 → 1` con regularización `L2`, `Dropout` y `EarlyStopping`) entrenado con validación cronológica para capturar relaciones no lineales.
- **Evaluación Out-of-Sample:** Partición temporal `80/20` sin fuga de datos (*data leakage*), métricas de clasificación (`Accuracy`, `Precision`, `Recall`, `F1-Score`, `ROC-AUC`, `Log-Loss`, `Brier Score`) y simulación comparativa frente a *Buy & Hold*.

## Archivos principales

- `analisis_bbajio.ipynb` — Notebook completo con descarga de datos, EDA, modelos y gráficas.
- `Reporte_Analisis_BBAJIO.docx` — Reporte detallado con portada editable, resultados y conclusiones.
- `bbajio_datos_yahoo.csv` / `bbajio_dataset_procesado.csv` — Series descargadas y variables procesadas.
