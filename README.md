Encuesta de vacunación en adultos: ¿El personal sanitario es parte de la solución o del problema?

Este repositorio contiene el código fuente y los datos anonimizados utilizados para el análisis estadístico del artículo sobre determinantes y barreras de vacunación en Argentina.

## Contenido del Repositorio

* **`analisis_vacunacion.Rmd`**: Script de R Markdown. Contiene la limpieza de datos, categorización de variables y modelos estadísticos.
* **`reporte_final.html`**: Salida compilada del análisis. Incluye las Tablas 3, 4, 5 y 6 con formato de publicación y visualización de código.
* **`base_vacunacion_anonima.csv`**: Base de datos primaria procesada y totalmente anonimizada para garantizar la privacidad de los participantes.

## Metodología Resumida

* **Diseño:** Estudio de corte transversal.
* **Análisis:** Se utilizaron modelos de regresión logística multivariada (GLM familia binomial) para estimar Odds Ratios ajustados (aOR).
* **Validación:** La bondad de ajuste de los modelos se evaluó mediante el Test de Hosmer-Lemeshow y el Área Bajo la Curva ROC (AUC).
* **Software:** El análisis se realizó en R versión 4.x utilizando las librerías `tidyverse`, `gtsummary` y `gt`.

## Reproducibilidad

Para reproducir el análisis:
1. Descargue el archivo `.csv` y el `.Rmd` en una misma carpeta local.
2. Abra el archivo `.Rmd` en RStudio.
3. Ejecute el comando "Knit" para generar el reporte.

---
*Este material se provee como soporte suplementario para la revisión por pares y la transparencia científica.*
