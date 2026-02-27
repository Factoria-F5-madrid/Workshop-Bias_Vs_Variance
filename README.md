# Sesgo (Bias) vs Varianza (Variance) en Machine Learning

Este notebook interactivo proporciona una guía completa para comprender y diagnosticar los conceptos fundamentales de Sesgo (Bias) y Varianza (Variance) en modelos de Machine Learning. A través de ejemplos prácticos y visualizaciones claras, exploramos cómo estos dos errores principales afectan el rendimiento de nuestros modelos y cómo podemos identificarlos y mitigarlos.

## Contenido

- **Introducción a Sesgo y Varianza:**
  - Definición conceptual de Sesgo (Underfitting) y Varianza (Overfitting) en el contexto de Machine Learning.

- **Caso 1: Regresión (Ejemplo Sintético con Sinusoide):**
  - Generación de datos sintéticos para ilustrar de forma sencilla el Underfitting (modelo simple), un ajuste idóneo, y el Overfitting (modelo complejo).
  - Uso de regresión polinómica para demostrar cómo el grado del polinomio impacta el sesgo y la varianza.
  - Análisis gráfico de las predicciones del modelo y los residuos para cada caso.

- **Caso 1: Regresión (Dataset California Housing):**
  - Aplicación de los conceptos de Sesgo y Varianza a un problema de regresión real utilizando el dataset California Housing.
  - Comparación entre un modelo con alta varianza (Overfitting) y un modelo balanceado mediante Regularización Ridge (L2).
  - Análisis detallado de métricas de regresión como R² y MSE para cuantificar el rendimiento y diagnosticar el problema.
  - Explicación de cómo la selección aleatoria de datos de prueba influye en la visualización, a diferencia de los datos secuenciales.

- **Caso 2: Clasificación (Dataset Cáncer de Mama):**
  - Exploración de cómo el sesgo y la varianza se manifiestan en la Frontera de Decisión en problemas de clasificación.
  - Introducción a los algoritmos no paramétricos y su tendencia natural a la alta varianza.

- **Herramientas de Diagnóstico Visual:**
  - **Gráfica de Análisis de Complejidad:**
    - Demostración con K-Nearest Neighbors (KNN) de cómo la Tasa de Error varía en función del hiperparámetro K.
    - Identificación del valor óptimo de K para un equilibrio entre sesgo y varianza.
  - **Curvas de Aprendizaje:**
    - Análisis de cómo el Score (Accuracy) del modelo cambia en función del Tamaño de las Muestras de Entrenamiento.
    - Diagnóstico visual de Underfitting (Alto Sesgo), Overfitting (Alta Varianza) y un modelo Equilibrado.
    - Explicación de cómo interpretar estas curvas para decidir si se necesitan más datos o un cambio en la complejidad del modelo.

- **Optimización Avanzada de Hiperparámetros:**
  - Discusión sobre estrategias para manejar múltiples hiperparámetros, incluyendo Grid Search, Randomized Search, Curvas de Validación y Optimización Bayesiana.

## Requisitos

Este notebook requiere las siguientes librerías de Python:

- `numpy`
- `matplotlib`
- `scikit-learn`

Se recomienda ejecutarlo en un entorno como Google Colab o Jupyter Notebook para una experiencia interactiva completa.

## Cómo Usar

1. Clona este repositorio.
2. Abre el archivo `.ipynb` en tu entorno preferido (Jupyter Lab, Jupyter Notebook, Google Colab).
3. Ejecuta las celdas secuencialmente para seguir el flujo de los ejemplos y las explicaciones.
4. Experimenta con los valores de los hiperparámetros para observar directamente su impacto en el sesgo y la varianza.

