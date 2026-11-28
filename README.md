# ConnectaTel_Analysis

Análisis exploratorio, limpieza de datos y hallazgos para el caso ConnectaTel.

## Objetivo del proyecto
Evaluar el comportamiento de los usuarios durante el año 2024, según los registros de su actividad telefónica, para ConnectaTel en Latinoamérica.

## Datasets utilizados
- `plans.csv`: Catálogo de planes y tarifas telefónicas.
- `users_latam.csv`: Registro de usuarios, datos personales, fechas de alta y bajas.
- `usage.csv`: Registros detallados de la actividad telefónica (llamadas y mensajes) centrados en 2024.

## Etapas del análisis
1. **Carga y exploración:** Revisión inicial de estructura, filas, columnas y tipos de datos.
2. **Calidad de datos:** Revisión de nulos, valores *sentinel* como `"?"` o `-999`, fechas fuera de rango y análisis MAR en duración/longitud.
3. **Limpieza:** Corrección de valores inválidos/*sentinel* y estandarización de fechas.
4. **Resumen por usuario:** Agregación de mensajes, llamadas y minutos por `user_id`, cruce con usuarios y métricas descriptivas/porcentuales por plan.
5. **Visualización:** Histogramas comparativos por plan para observar forma de distribución y posibles valores extremos.

## Cómo ejecutar el notebook
1. Abre el archivo `.ipynb` en **Google Colab** (o en Jupyter Notebook).
2. Verifica o actualiza la ruta de los archivos CSV (`plans.csv`, `users_latam.csv`, `usage.csv`) según dónde los tengas alojados.
3. Ejecuta las celdas en orden de arriba hacia abajo para reproducir los resultados.

## Guía rápida de reproducción
- **Dependencias:** `pandas`, `numpy`, `matplotlib`, `seaborn`.
- **Flujo recomendado:** Ejecuta primero la carga y limpieza antes de generar las tablas agregadas (`usage_agg` / `user_profile`) y los gráficos finales.
  
