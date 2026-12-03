# Proyecto-Clustering-INEC-2022
Segmentación con K-Means de nacidos vivos y defunciones fetales en Ecuador (INEC 2022) para apoyar decisiones de salud pública.

# Clustering de Nacidos Vivos y Defunciones Fetales – Ecuador 2022

Proyecto de Fundamentos de Ciencia de Datos e IA (FCDIA) – ESPOL, Paralelo 1, Grupo 5.
Autora: Laura Sophia Jácome Soto

## Objetivo
Identificar perfiles de madres y gestaciones a partir de los registros oficiales del INEC 2022,
para proponer estrategias al Ministerio de Salud Pública del Ecuador que reduzcan el bajo peso
al nacer y las defunciones fetales.

## Datos
- Registro Estadístico de Nacidos Vivos 2022 (ENV_2022)
- Registro Estadístico de Defunciones Fetales 2022 (EDF_2022)

Los archivos están incluidos en este repositorio. También pueden descargarse desde la fuente oficial:
INEC – https://www.ecuadorencifras.gob.ec/nacidos-vivos-y-defunciones-fetales-2022

Variables usadas: edad de la madre, controles prenatales, semanas de gestación, peso,
nivel de instrucción, estado civil, alfabetismo, área de residencia, tipo de parto, etnia
y asistencia del parto.

## Metodología
1. **Limpieza de datos:** eliminación de duplicados, normalización de texto (minúsculas y sin
   tildes), reemplazo de "sin información" e "ignorado" por valores nulos, conversión de tipos
   y eliminación de valores faltantes.
2. **Agregación:** promedio de edad materna según estado civil.
3. **Escalado:** estandarización de variables numéricas con StandardScaler.
4. **Clustering:** K-Means con selección de k mediante el método del codo.
5. **Interpretación:** análisis de los clústeres y recomendaciones de política pública.

## Preguntas de negocio
1. ¿Cómo optimizar el seguimiento gestacional para priorizar a madres con riesgo de bajo peso al nacer?
2. ¿Cómo adaptar la atención prenatal según el estado civil para reducir defunciones fetales?
3. ¿Cómo usar la relación entre edad materna y peso fetal para prevenir defunciones en etapas críticas?
4. ¿Cómo programar ecografías según semana de gestación y peso fetal?

## Herramientas
Python, Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn, Google Colab

## Cómo ejecutarlo
1. Abre el notebook en Google Colab.
2. Sube `ENV_2022.csv` y `EDF_2022.csv` a `/content/`.
3. Ejecuta todas las celdas (Entorno de ejecución → Ejecutar todo).
