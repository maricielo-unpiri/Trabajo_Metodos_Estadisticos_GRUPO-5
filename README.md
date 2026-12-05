# Sistematización de Métodos Estadísticos – Grupo 5

> **Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
> **Escuela Profesional:** Medicina Humana  
> **Asignatura:** Métodos Estadísticos (Ciclo 2026-II)  
> **Docente:** Segundo Vicente Castro López  
> **Autora:** Umpiri Calla, Maricielo  
> **Grupo:** Grupo 5  

## Descripción del proyecto
Repositorio en GitHub destinado a la documentación reproducible del análisis estadístico de datos clínicos y epidemiológicos mediante **R**, **RStudio** y **Quarto**. Este trabajo integra el desarrollo realizado a lo largo de **tres semanas** del curso:

- **Cohorte clínica principal (`complicaciones_pie_diab.csv`):** 262 registros (131 casos y 131 controles) donde se aplican técnicas de agrupamiento no supervisado (**PC 4.1**) e imputación múltiple con MICE (**PC 4.2**, imputando `urea` e `hipertensión` y manteniendo sin imputar las complicaciones que no corresponden al grupo control).
- **Módulo complementario de investigación (`Anemia infantil en niños de Cusco`):** Análisis exploratorio, visual y muestral sobre niños de 6 a 35 meses en Cusco (base oficial INS/MINSA 2023), desarrollado de forma progresiva en tres etapas (**Semana 1**, **Semana 5** y **Semana 6**).

## Objetivo general
Sistematizar los procedimientos de análisis estadístico descriptivo, visual, muestral, de agrupamiento e imputación múltiple en documentos reproducibles, asegurando orden, interpretación clínica y trazabilidad en GitHub.

## Objetivos específicos
- Organizar y preparar las bases de datos clínicas (`complicaciones_pie_diab.csv`) y epidemiológicas (anemia infantil en Cusco) en RStudio.
- Aplicar métodos de agrupamiento no supervisado (jerárquico y K-Means) para identificar perfiles clínicos en la cohorte (`PC 4.1`).
- Diagnosticar patrones de datos faltantes y ejecutar imputación múltiple mediante MICE sobre `urea` e `hipertensión` (`PC 4.2`).
- Desarrollar el análisis complementario de anemia infantil en Cusco a lo largo de tres semanas: resumen descriptivo inicial (**Semana 1**), cinco visualizaciones comparativas en `ggplot2` (**Semana 5**) y cálculo de tamaño de muestra con `epiR` (**Semana 6**).

## Desarrollo por semanas y prácticas

| Etapa / Semana | Archivo | Base de datos | Qué se realizó en cada punto |
| :--- | :--- | :--- | :--- |
| **PC 4.1 (Agrupamiento)** | `grupo_05_pc_4_1.qmd` | `complicaciones_pie_diab.csv` | Estandarización, agrupamiento jerárquico, K-Means, análisis de silueta y perfilamiento clínico |
| **PC 4.2 (Imputación MICE)** | `grupo_05_pc_4_2.qmd` | `complicaciones_pie_diab.csv` | Patrones de ausencia, prueba MCAR de Little, 20 imputaciones con MICE y análisis de sensibilidad |
| **Semana 1 (Anemia Cusco)** | `anemia cusco.qmd` | Base INS/MINSA 2023 (Cusco) | Organización de datos (6 a 35 meses), Tabla 1 descriptiva y gráfico inicial de prevalencia provincial |
| **Semana 5 (Visualización)** | `anemia cusco.qmd` | Base INS/MINSA 2023 (Cusco) | Cinco gráficos en `ggplot2`: Lollipop vs. promedio, barras agrupadas, barras apiladas, burbujas y carga por distrito |
| **Semana 6 (Diseño muestral)** | `anemia cusco.qmd` | Base INS/MINSA 2023 (Cusco) | Cálculo de tamaño de muestra con `epiR` ($P_y = 20.39\%$, IC 95%, precisión 5% $\rightarrow n = 250$ niños) |

## Estructura del repositorio
- **`data/`**: Base clínica principal (`complicaciones_pie_diab.csv`) y archivos de clase.
- **`data_anemia/`**: Base de datos oficial utilizada para el estudio de anemia infantil en Cusco.
- **`practica calificada/`**: Documentos Quarto (`.qmd`) y reportes generados de las prácticas calificadas y del análisis de anemia.
- **`scripts/`**: Scripts y códigos auxiliares de apoyo.
- **`resultados_tablas/`**: Tablas estadísticas exportadas desde R.
- **`resultados-graficos/`**: Gráficos del análisis de pie diabético.
- **`resultados_graficos_anemia/`**: Gráficos generados para el módulo de anemia en Cusco.
- **[Diccionario de datos](diccionario%20de%20datos.md)**: Descripción detallada de las variables utilizadas en el proyecto.

## Reproducibilidad
1. Clonar o descargar este repositorio y abrir el proyecto en RStudio.
2. Verificar que las bases de datos estén dentro de `data/` y `data_anemia/`, y contar con los paquetes de R instalados (`tidyverse`, `readxl`, `here`, `rio`, `knitr`, `gtsummary`, `epiR`, `mice`, `factoextra`, `cluster`).
3. Abrir los archivos `.qmd` y ejecutar **Render** para reproducir los informes y gráficos.

## Estado del proyecto
Completado.
