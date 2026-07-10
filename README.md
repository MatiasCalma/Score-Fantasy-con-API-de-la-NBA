# Score Fantasy NBA

Este repositorio contiene un pipeline analítico desarrollado en Jupyter Notebooks para la extracción, procesamiento, ingeniería de características y modelado de datos de la NBA utilizando `nba_api`, con el objetivo de predecir o calcular puntajes para Fantasy NBA.

---

## Orden y Flujo de Ejecución

Para replicar el procesamiento de datos y el entrenamiento del modelo correctamente, debes ejecutar los notebooks en el siguiente orden secuencial:

### 1. `nba_api_Playbyplay y tokenizacion.ipynb`
* **Función principal:** Extrae los registros detallados de jugada por jugada (*play-by-play*) de los partidos y realiza la tokenización o transformación de las secuencias de eventos del juego.
* **Cómo ejecutarlo:** Ejecuta este segundo notebook para procesar el comportamiento detallado en cancha de los encuentros.

### 2. `nba_api_procesamiento dataset.ipynb`
* **Función principal:** Se conecta a la API de la NBA para realizar la extracción inicial de las estadísticas generales de partidos y jugadores, estructurando la base de datos principal.
* **Cómo ejecutarlo:** Abre el notebook y ejecuta todas las celdas de arriba hacia abajo para generar los datos estadísticos base.

### 3. `Train dataset completo.ipynb`
* **Función principal:** Consolida y fusiona todas las fuentes de información procesadas en los pasos anteriores (estadísticas base y datos de *play-by-play*/tokenización) en un único gran dataset unificado.
* **Cómo ejecutarlo:** Ejecuta las celdas en orden para unificar los datos previos en una sola estructura analítica lista para filtrar.

### 4. `Train dataset 30variables.ipynb`
* **Función principal:** Aplica procesos de selección de características (*feature selection*) sobre el dataset completo, reduciéndolo y optimizándolo a las 30 variables más relevantes y predictivas.
* **Cómo ejecutarlo:** Corre el notebook para generar el subconjunto de datos final que utilizará el algoritmo de Machine Learning.

### 5. `Entrenamiento.ipynb`
* **Función principal:** Carga el dataset refinado con las 30 variables y realiza el entrenamiento, ajuste y validación del modelo encargado de calcular el score de Fantasy.
* **Cómo ejecutarlo:** Ejecuta las celdas de este último script para entrenar el modelo de forma definitiva.

---

## Requisitos e Instalación

Asegúrate de tener instalado un entorno de Python con las librerías estándar de ciencia de datos y la interfaz de la API de la NBA:
```bash
pip install pandas numpy scikit-learn nba_api jupyter
