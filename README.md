# 📊 Análisis de Eficiencia Operativa: Identificación de Operadores Ineficaces

## 🎯 Objetivo del Proyecto
El objetivo principal de este análisis fue desarrollar un sistema de métricas para identificar operadores con bajo rendimiento en un servicio de telefonía virtual. El fin es optimizar los costos operativos y mejorar la calidad del servicio al cliente.

## 🛠️ Herramientas Utilizadas
* **Python (Pandas & NumPy):** Para la limpieza de datos, manejo de valores ausentes y procesamiento de grandes volúmenes de registros de llamadas.
* **Matplotlib & Seaborn:** Creación de visualizaciones estratégicas para la toma de decisiones.
* **Estadística Descriptiva:** Establecimiento de umbrales basados en promedios y desviaciones estándar para categorizar el desempeño.

## 📈 Metodología y Hallazgos
Se analizaron más de mil operadores basándose en tres criterios clave:
1. **Llamadas perdidas:** Identificación de ineficiencia en la atención de llamadas entrantes.
2. **Tiempos de espera:** Análisis de la prontitud de respuesta.
3. **Duración de llamadas:** Evaluación de la resolución efectiva.

### Resultados de la Segmentación:
Tras el análisis, se categorizó a la fuerza operativa de la siguiente manera:
* **Eficientes:** 639 operadores (58.5%)
* **Promedio:** 362 operadores (33.1%)
* **Ineficientes:** 91 operadores (8.3%)

> **Impacto:** La identificación de estos **91 operadores ineficientes** permite a la gerencia dirigir esfuerzos específicos de capacitación o reestructuración, optimizando directamente el ROI del departamento.

## 📂 Estructura del Repositorio
* `telecom_analysis.ipynb`: Cuaderno con el proceso completo de ETL, EDA y análisis estadístico.
* `datasets/`: Carpeta con los datos procesados (anonimizados).