# Diccionario de Funciones en R – Proyecto Métodos Estadísticos (Grupo 5)

Este diccionario documenta todas las funciones empleadas en los scripts y documentos Quarto (`.qmd`) del repositorio, organizadas por etapa de análisis.

---

## 1. Entorno, rutas, importación y manipulación de datos

| Función | Paquete | Descripción y uso en el proyecto |
| :--- | :--- | :--- |
| `library()` | `base` | Carga en la sesión activa los paquetes requeridos para el análisis. |
| `here()` | `here` | Construye rutas relativas a la raíz del proyecto para garantizar reproducibilidad en cualquier computadora. |
| `import()` | `rio` | Importa bases de datos (`.csv`, `.xlsx`, `.sav`, `.Rdata`) detectando automáticamente el formato. |
| `file.exists()` | `base` | Comprueba (`TRUE`/`FALSE`) si un archivo existe en la ruta especificada. |
| `str()` | `base` | Muestra la estructura interna de un objeto, el tipo de cada variable y una vista preliminar de sus valores. |
| `head()` | `base` | Muestra las primeras filas de un conjunto de datos o matriz. |
| `summary()` | `base` | Genera medidas resumen de variables (mínimo, cuartiles, mediana, media, máximo) o resultados de modelos ajustados. |
| `filter()` | `dplyr` | Filtra filas que cumplen determinadas condiciones lógicas (como excluir `NA` o seleccionar categorías válidas). |
| `select()` | `dplyr` | Selecciona, reordena o renombra columnas específicas de un data frame. |
| `rename()` | `dplyr` | Cambia el nombre de una o más columnas. |
| `mutate()` | `dplyr` | Crea nuevas variables o transforma columnas existentes. |
| `mutate_if()` | `dplyr` | Transforma columnas que cumplen una condición lógica (por ejemplo, convertir variables `character` a `factor`). |
| `across()` | `dplyr` | Aplica una misma función a múltiples columnas dentro de `mutate()` o `summarise()`. |
| `group_by()` | `dplyr` | Agrupa los registros según una o más variables categóricas para calcular resúmenes por grupo. |
| `summarise()` | `dplyr` | Resume los datos en indicadores agregados (media, desviación estándar, mediana, conteos). |
| `count()` | `dplyr` | Cuenta el número de observaciones por categoría o combinación de categorías. |
| `drop_na()` | `tidyr` | Elimina filas con valores perdidos (`NA`) en las variables seleccionadas. |
| `pivot_longer()` | `tidyr` | Transforma datos de formato ancho a formato largo para graficar múltiples indicadores en `ggplot2`. |
| `row_number()` | `dplyr` | Genera un identificador correlativo por fila (`1, 2, 3...`). |
| `column_to_rownames()` | `tibble` | Convierte una columna en nombres de fila antes de escalar matrices numéricas. |
| `tibble()` / `data.frame()` | `tibble` / `base` | Crean tablas de datos directamente desde R. |
| `c()` / `list()` | `base` | Combinan elementos en un vector (`c`) o agrupan parámetros y etiquetas en listas (`list`). |
| `ifelse()` / `case_when()` | `base` / `dplyr` | Clasifican observaciones según condiciones lógicas (por ejemplo, categorías de IMC o codificación binaria `1`/`0`). |
| `str_trim()` | `stringr` | Elimina espacios en blanco al inicio y al final de cadenas de texto. |
| `factor()` / `as.factor()` | `base` | Convierte variables en factores categóricos y define el orden de sus niveles. |
| `relevel()` | `base` | Reordena los niveles de un factor para fijar la categoría de referencia (`ref = ...`). |
| `droplevels()` | `base` | Elimina niveles vacíos de un factor tras filtrar observaciones. |
| `is.na()` / `colSums()` | `base` | `is.na()` identifica valores perdidos y `colSums(is.na(...))` contabiliza los `NA` por variable. |

---

## 2. Estadística descriptiva, tablas cruzadas y pruebas de hipótesis

| Función | Paquete | Descripción y uso en el proyecto |
| :--- | :--- | :--- |
| `mean()` / `sd()` | `base` | Calculan la media aritmética y la desviación estándar de variables numéricas. |
| `n()` / `sum()` | `dplyr` / `base` | `n()` cuenta registros dentro de un grupo y `sum()` suma valores numéricos. |
| `paste0()` | `base` | Concatena textos y valores numéricos sin espacios (por ejemplo, añadir `"%"` en etiquetas). |
| `table()` | `base` | Construye tablas de frecuencias simples o tablas de contingencia (`2x2` o `k x m`). |
| `prop.table()` | `base` | Convierte una tabla de frecuencias absolutas en proporciones (globales, por fila o por columna). |
| `addmargins()` | `base` | Agrega totales marginales a filas y/o columnas de una tabla. |
| `kable()` | `knitr` | Formatea tablas limpias en Markdown/HTML con título (`caption`), alineación y decimales. |
| `chisq.test()` | `stats` | Ejecuta pruebas de Chi-cuadrado de bondad de ajuste o de independencia entre variables categóricas. |
| `shapiro.test()` | `stats` | Evalúa el supuesto de normalidad de variables continuas mediante la prueba de Shapiro-Wilk. |

---

## 3. Visualización de datos con `ggplot2` y gráficos compuestos

| Función | Paquete | Descripción y uso en el proyecto |
| :--- | :--- | :--- |
| `ggplot()` | `ggplot2` | Inicializa un gráfico y vincula el conjunto de datos. |
| `aes()` | `ggplot2` | Mapea variables a propiedades visuales (`x`, `y`, `fill`, `color`, `size`, `label`). |
| `after_stat()` | `ggplot2` | Accede a estadísticos calculados internamente por `ggplot2` (como `count` o `density`). |
| `geom_bar()` / `geom_col()` | `ggplot2` | Generan gráficos de barras (`geom_bar` cuenta casos; `geom_col` representa valores ya calculados). |
| `geom_histogram()` | `ggplot2` | Construye histogramas de frecuencia o densidad para variables continuas. |
| `geom_boxplot()` | `ggplot2` | Dibuja diagramas de cajas y bigotes para evaluar mediana, dispersión y valores atípicos. |
| `geom_point()` | `ggplot2` | Grafica puntos de dispersión, burbujas o marcadores en gráficos tipo *lollipop*. |
| `geom_segment()` | `ggplot2` | Traza segmentos entre dos coordenadas (utilizado en gráficos *lollipop*). |
| `geom_hline()` / `geom_vline()` | `ggplot2` | Añaden líneas de referencia horizontales o verticales
