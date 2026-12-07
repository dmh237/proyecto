# Alerta temprana de dengue con procesamiento distribuido

Proyecto final del curso *Cómputo Distribuido y Paralelo* (ISIA-104, UPAO).

## Enlaces del proyecto

- Diapositivas: (https://canva.link/s5hjcc4b7pm7hd5)
- Google Colab: [colab.research.google.com/drive/1LhyZl4BsIJ9knz8R8d_naWp9SXUW-TSH](https://colab.research.google.com/drive/1LhyZl4BsIJ9knz8R8d_naWp9SXUW-TSH?usp=sharing)
- Carpeta del dataset en Google Drive: [drive.google.com/drive/folders/1Vt41EqGCPb0X5aFw0wGufuIPmzhOvxMI](https://drive.google.com/drive/folders/1Vt41EqGCPb0X5aFw0wGufuIPmzhOvxMI)
- Informe: (https://docs.google.com/document/d/1HwFKcJdKgbRhcYK2PH1XOWGl13CnwdHDT6kcAASQkzE/edit?tab=t.0)
- Dataset original: [Carpeta en Google Drive](https://drive.google.com/drive/folders/1Vt41EqGCPb0X5aFw0wGufuIPmzhOvxMI)
- Predicciones generadas: [`resultados/alertas.csv`](resultados/alertas.csv)
- Dashboard: (https://proyectofinalcomputo.netlify.app/)

> **Nota:** el archivo `resultados/alertas.csv` debe descargarse del repositorio y cargarse en el dashboard con el botón **Cargar mi CSV**. El archivo debe contener la columna `probabilidad_riesgo_alto`.


## Descripción

El proyecto implementa una solución distribuida de Machine Learning para la alerta temprana de dengue en el Perú. Con los casos históricos de dengue (2000–2025), construye indicadores semanales por distrito y entrena un modelo Random Forest para estimar la probabilidad de riesgo alto en la semana siguiente. El procesamiento se organiza con una arquitectura maestro–trabajador, con fases tipo MapReduce, multiprocesamiento y reintentos ante fallos.

## Temas del curso aplicados

- **MapReduce (Semana 5):** los registros se dividen en bloques, cada bloque calcula resultados parciales (*Map*) y la fase *Reduce* los consolida en una tabla semanal por distrito.
- **Multiprocesamiento (Semana 3):** tareas de preparación, entrenamiento y generación de alertas se ejecutan en paralelo con `ProcessPoolExecutor`, comparando tiempos secuenciales y paralelos.
- **Arquitectura maestro–trabajador (Semana 5):** un proceso maestro reparte particiones por departamento a varios trabajadores y reúne sus predicciones.
- **Tolerancia a fallos (Semana 9):** si un trabajador falla, el maestro registra el error y reintenta la tarea en un nuevo proceso.

## Contenido del notebook

- **Análisis del dataset:** estructura, estadísticas descriptivas, calidad de datos (faltantes, duplicados, rangos inválidos y outliers con IQR), balance de clases y gráficos exploratorios.
- **Selección y tratamiento:** variables predictoras (casos, casos de la semana anterior, casos de las últimas 4 semanas y semana epidemiológica), codificación, escalado y partición temporal (entrenamiento 2000–2021, prueba 2022–2025).
- **Fase Map y Reduce:** procesamiento paralelo por bloques aleatorios y consolidación semanal por ubigeo, con semanas sin casos completadas en cero.
- **Modelo distribuido:** cada trabajador entrena un Random Forest con sus departamentos y evalúa en el periodo de prueba.
- **Tolerancia a fallos:** prueba controlada de reintento con un fallo simulado en un trabajador.
- **Rendimiento:** comparación secuencial frente a paralelo, speedup, memoria (RSS) y comparación contra una línea base mayoritaria.
- **Alertas:** probabilidad de riesgo alto por distrito y semana, con niveles BAJO, MEDIO y ALTO, y tabla de zonas priorizadas.

## Tecnologías

- Python 3
- pandas, NumPy
- scikit-learn (Random Forest, métricas y línea base)
- concurrent.futures (multiprocesamiento)
- psutil (monitoreo de memoria)
- matplotlib y seaborn (gráficos)
- gdown (descarga del dataset desde Google Drive)
- Google Colab (entrenamiento y experimentación)

## Ejecución

### En Google Colab (recomendado)

Abre el notebook con el siguiente botón y ejecuta las celdas en orden:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1LhyZl4BsIJ9knz8R8d_naWp9SXUW-TSH?usp=sharing)

### Localmente

```bash
pip install -r requirements.txt
jupyter notebook proyecto_dengue_distribuido_colab_final.ipynb
```

> La celda de descarga usa `gdown` y requiere que el archivo `dengue_peru_2000_2025.zip` sea accesible desde Google Drive. Al ejecutarse localmente, la ruta `/content/` del notebook deberá cambiarse por una carpeta local.

## Estructura del repositorio

```
.
├── proyecto_dengue_distribuido_colab_final.ipynb
├── requirements.txt
└── README.md
```

## Nota

El dataset utilizado proviene de la información pública de dengue del Perú (2000–2025), disponible en datosabiertos.gob.pe, y se descarga desde una carpeta pública de Google Drive. El proyecto tiene fines académicos y no reemplaza los sistemas oficiales de vigilancia epidemiológica.
