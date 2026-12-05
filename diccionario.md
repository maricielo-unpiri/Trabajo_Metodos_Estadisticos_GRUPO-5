# Diccionario de Variables – Grupo 8

Este documento detalla las variables empleadas en las prácticas calificadas y sesiones del curso de **Métodos Estadísticos** (UPSJB), organizadas según la base de datos utilizada.

## 1. Base principal: `covid_19_diabetes.csv`
Cohorte clínica de **686 pacientes** evaluados por COVID-19 (matriz original de 85 variables).

### Variables originales utilizadas
| Variable | Tipo | Descripción | Unidad / Categorías |
| :--- | :--- | :--- | :--- |
| `Edad` | Numérica continua | Edad biológica del paciente | Años |
| `duraci_hospita_diaz` | Numérica discreta | Tiempo de permanencia hospitalaria | Días |
| `Glucosa` | Numérica continua | Concentración sérica de glucosa | mg/dL |
| `Saturación_O2` | Numérica continua | Saturación arterial de oxígeno | % |
| `Presión_arterial_media` | Numérica continua | Presión arterial media (renombrada `PAM` en gráficos) | mmHg |
| `Plaquetas` | Numérica continua | Recuento hematológico de plaquetas | Recuento celular |
| `Glóbulos_blancos` | Numérica continua | Recuento de glóbulos blancos (leucocitos) | Recuento celular |
| `diabetes_mell_complicada` | Categórica nominal | Presencia de diabetes mellitus complicada | Sí / No (ref.: No) |
| `desenla_fallecido` | Categórica nominal | Desenlace clínico de mortalidad hospitalaria | Sí / No (ref.: No) |
| `severidad` | Categórica ordinal | Nivel de severidad clínica del paciente al ingreso | Niveles de severidad |
| `pac_fue_hospital` | Categórica nominal | Condición de ingreso hospitalario del paciente | Sí / No |

### Variables derivadas / recodificadas en el análisis
| Variable | Origen | Tipo | Criterio de codificación |
| :--- | :--- | :--- | :--- |
| `estado_respiratorio` | `Saturación_O2` | Categórica ordinal | `Hipoxia_Severa` (< 90%), `Hipoxia_Leve` (90% a < 95%), `Normal` (≥ 95%) |
| `diab_comp` / `diabetes_comp` | `diabetes_mell_complicada` | Factor dicotómico | Nivel de referencia fijado en `"No"` para regresión logística y Poisson |
| `fallecido` / `mortalidad` | `desenla_fallecido` | Factor dicotómico | Nivel de referencia fijado en `"No"` (vivo) como desenlace binario |

---

## 2. Base de supervivencia: `complicaciones_pie_diab.csv`
Base utilizada en el análisis de tiempo a evento (curvas de Kaplan-Meier, prueba Log-rank y regresión de Cox).

| Variable | Tipo | Descripción | Unidad / Categorías |
| :--- | :--- | :--- | :--- |
| `tiempo_de_enfermedad` | Numérica continua | Tiempo de evolución de la diabetes (renombrada `tiempo`) | Años |
| `amputación` | Categórica nominal | Presencia de amputación de extremidad (evento de interés) | Sí / No |
| `estado` *(derivada)* | Numérica binaria | Codificación de `amputación` para `Surv()` | `1` = Amputación, `0` = Censurado |
| `sexo` | Categórica nominal | Sexo del paciente | Varón / Mujer |
| `obesidad` | Categórica nominal | Presencia de obesidad clínica | Factor (Sí / No) |
| `hipertensión` | Categórica nominal | Antecedente de hipertensión arterial | Factor (Sí / No) |

---

## 3. Base de sesión descriptiva: `s04_diabetes.csv`
Dataset de práctica de clase con **768 observaciones** (11 variables en el archivo original; 9 utilizadas en el resumen descriptivo y Tabla 1).

| Variable | Tipo | Descripción | Unidad / Categorías |
| :--- | :--- | :--- | :--- |
| `Edad` | Numérica discreta | Edad del paciente | Años |
| `grupo_edad` | Categórica ordinal | Grupo etario | `≤25`, `26-35`, `36-50`, `>50` |
| `Embarazos` | Numérica discreta | Número de embarazos registrados | Conteo |
| `Glucosa` | Numérica continua | Nivel de glucosa | mg/dL |
| `imc` | Numérica continua | Índice de masa corporal (presenta valores perdidos) | Numérico |
| `insulina` | Numérica continua | Nivel sérico de insulina | mIU/L |
| `insulina_cat` | Categórica ordinal | Nivel categorizado de insulina (374 valores perdidos) | `Baja (<30)`, `Normal (30-150)`, `Alta (>150)` mIU/L |
| `grosor_pliegue_cut_triceps` | Numérica continua | Grosor del pliegue cutáneo del tríceps | Numérico |
| `Diabetes` | Categórica nominal | Diagnóstico de diabetes mellitus | Sí / No (original: `Si` / `No`) |