# Sistematización de Métodos Estadísticos – Grupo 5

> **Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
> **Escuela Profesional:** Medicina Humana  
> **Asignatura:** Métodos Estadísticos (Ciclo 2026-II)  
> **Docente:** Segundo Vicente Castro López  
> **Autora:** Umpiri Calla, Maricielo  
> **Grupo:** Grupo 5  

## Descripción del proyecto
Repositorio en GitHub destinado a la documentación reproducible del proceso de análisis estadístico de datos clínicos y epidemiológicos mediante **R**, **RStudio** y **Quarto**. Reúne el análisis de agrupamiento (**PC 4.1**) e imputación múltiple de datos faltantes con MICE (**PC 4.2**) sobre **`complicaciones_pie_diab.csv`** (262 registros: 131 casos y 131 controles), además de un módulo complementario de visualización sobre **anemia infantil en niños de Cusco** (6 a 35 meses, base INS/MINSA 2023).

## Objetivo general
Sistematizar los procedimientos de análisis estadístico descriptivo, visual, de agrupamiento e imputación múltiple en documentos reproducibles para facilitar la organización, interpretación y verificación de los resultados.

## Objetivos específicos
- Organizar, verificar y preparar las bases de datos clínicas y epidemiológicas en RStudio.
- Aplicar técnicas de aprendizaje no supervisado (agrupamiento) para identificar perfiles en la cohorte (`PC 4.1`).
- Diagnosticar patrones de datos faltantes y ejecutar imputación múltiple con MICE (imputando `urea` e `hipertensión`, y manteniendo sin imputar las complicaciones que no corresponden al grupo control) (`PC 4.2`).
- Elaborar visualizaciones y tablas estadísticas reproducibles (incluyendo el análisis complementario de anemia infantil en Cusco) y documentar su control de versiones en GitHub.

## Metodología
1. **Organización de datos:** Almacenamiento de las bases en `data/` y `data_anemia/`, junto con la documentación de variables.
2. **Limpieza y diagnóstico:** Revisión de estructura, verificación de casos y controles y diagnóstico de valores perdidos.
3. **Análisis de agrupamiento (PC 4.1):** Aplicación de métodos de agrupamiento y evaluación de perfiles clínicos.
4. **Imputación múltiple (PC 4.2):** Imputación con MICE para `urea` e `hipertensión` preservando la estructura clínica de la cohorte.
5. **Visualización complementaria (Anemia en Cusco):** Exploración descriptiva y gráficos con `ggplot2` sobre prevalencia, volumen y carga distrital/provincial.
6. **Reporte reproducible:** Generación de documentos Quarto (`.qmd`), exportación de tablas y gráficos y control de versiones en GitHub.

## Estructura del repositorio
- **`data/`**: Base clínica principal (`complicaciones_pie_diab.csv`) y datos del curso.
- **`data_anemia/`**: Base de datos utilizada para el análisis complementario de anemia infantil en Cusco.
- **`practica calificada/`**: Documentos reproducibles en Quarto (`.qmd`) correspondientes a las prácticas calificadas (`PC 4.1`, `PC 4.2` y análisis de anemia).
- **`scripts/`**: Códigos auxiliares de apoyo para el procesamiento de datos.
- **`resultados_tablas/`**: Tablas estadísticas generadas desde R.
- **`resultados-graficos/`**: Gráficos del análisis principal de pie diabético.
- **`resultados_graficos_anemia/`**: Gráficos generados para el módulo de anemia en Cusco.
- **[Diccionario de datos](diccionario%20de%20datos.md)**: Descripción de las variables del conjunto de datos.

## Reproducibilidad
1. Clonar o descargar el repositorio y abrir el proyecto en RStudio.
2. Verificar que las bases de datos estén ubicadas en `data/` y `data_anemia/` y contar con los paquetes necesarios (`tidyverse`, `here`, `rio`, `readxl`, `knitr`, `gtsummary`, `mice`, `factoextra`, `cluster`, entre otros).
3. Abrir los archivos `.qmd` y ejecutar **Render** para reproducir los reportes.

## Estado del proyecto
Completado.
