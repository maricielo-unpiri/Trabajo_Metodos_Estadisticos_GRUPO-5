# Sistematización de Métodos Estadísticos – Grupo 5

> **Universidad:** Universidad Privada San Juan Bautista (UPSJB)  
> **Escuela Profesional:** Medicina Humana  
> **Asignatura:** Métodos Estadísticos (Ciclo 2026-II)  
> **Docente:** Segundo Vicente Castro López  
> **Autora:** Umpiri Calla, Maricielo  
> **Grupo:** Grupo 5  

## Descripción del proyecto
Repositorio en GitHub destinado a la documentación reproducible del proceso de análisis estadístico de datos clínicos mediante R, RStudio y Quarto. Reúne el desarrollo completo de los análisis de agrupamiento (**PC 4.1**) e imputación múltiple de datos faltantes con MICE (**PC 4.2**), incluyendo procedimiento, resultados e interpretación.

El estudio se realiza sobre la base de datos **`complicaciones_pie_diab.csv`**, compuesta por **262 registros** (131 casos y 131 controles). En la PC 4.2 se imputan los valores perdidos de **urea** e **hipertensión**, manteniendo sin imputar las complicaciones que no corresponden al grupo control.

## Objetivo general
Sistematizar los procedimientos de análisis estadístico avanzado (agrupamiento no supervisado e imputación múltiple) en documentos reproducibles para facilitar la organización, interpretación y verificación de los resultados clínicos.

## Objetivos específicos
- Organizar, verificar y preparar la base de datos clínica `complicaciones_pie_diab.csv` para su análisis en RStudio.
- Aplicar técnicas de aprendizaje no supervisado (agrupamiento) para identificar perfiles en la cohorte (PC 4.1).
- Diagnosticar patrones de datos faltantes y aplicar imputación múltiple mediante MICE sobre las variables urea e hipertensión, respetando la estructura de casos y controles (PC 4.2).
- Exportar tablas y gráficos estadísticos pertinentes, manteniendo control de versiones y documentación clara en GitHub.

## Metodología
1. **Organización de datos:** Almacenamiento de la base `complicaciones_pie_diab.csv` en `data/` y documentación de variables.
2. **Exploración y limpieza:** Revisión de estructura, verificación de los 131 casos y 131 controles y diagnóstico de valores perdidos.
3. **Análisis de agrupamiento (PC 4.1):** Aplicación de algoritmos de agrupamiento y visualización de resultados.
4. **Imputación múltiple (PC 4.2):** Imputación con MICE para urea e hipertensión, preservando sin imputar las complicaciones propias de los casos que no aplican a controles.
5. **Reporte reproducible:** Generación de documentos en Quarto (`.qmd`), exportación de tablas y gráficos e interpretación clínica de los hallazgos.

## Estructura del repositorio
- **`data/`**: Bases de datos utilizadas en el análisis (`complicaciones_pie_diab.csv`).
- **`practica calificada/`**: Documentos Quarto (`.qmd`) correspondientes a las
