# Movilidad urbana y productividad económica

**Pregunta de negocio:** ¿Cómo preparar e integrar datos de tráfico y economía para explorar diferencias entre ciudades?

[Ver notebook](https://github.com/maicodgonzalez/analysis-everpeak/blob/main/S5%20ladb_mobility_economy_project_student.ipynb)

Proyecto formativo de preparación e integración de datos de movilidad urbana y economía, con fuentes identificadas en el material como TomTom y OECD.

## Proceso de trabajo

- Exploración de dos fuentes con distinta estructura y granularidad.
- Normalización de fechas, ciudades, países y valores numéricos.
- Filtrado y combinación de información urbana y económica.
- Exploración gráfica y revisión de observaciones atípicas.

## Estado de la interpretación

El proyecto permite revisar el proceso de preparación y unión de datos. Las conclusiones cuantitativas están pendientes de revisión: el notebook contiene interpretaciones de signo opuesto para la asociación entre congestión y PIB.

Antes de consolidar conclusiones se debe verificar la unidad ciudad-año, la unicidad de las claves de unión, las unidades de retraso y las escalas monetarias. No se presenta una estimación validada de retorno económico por inversión en transporte.

## Datos y herramientas

Archivos usados: `tomtom_traffic.csv` y `oecd_city_economy.csv`. Python, pandas, NumPy, Seaborn, Matplotlib y Jupyter Notebook. Los CSV corresponden al entorno formativo; se debe verificar su procedencia y permiso de redistribución antes de publicarlos.

## Revisión y reproducción

El notebook está disponible para lectura en GitHub. Usa rutas `/datasets/...`; requiere los archivos autorizados y adaptar esas rutas para ejecutarse en otro equipo. No se incluye actualmente un entorno de dependencias versionado.

## Limitaciones

Unir observaciones frecuentes de tráfico con un indicador económico anual puede repetir valores y afectar la inferencia. La asociación descriptiva no permite atribuir cambios de productividad a inversiones de transporte. Cualquier recomendación de inversión requiere evidencia y análisis adicional.
