# CHANGELOG

## v1.0 - Creación del proyecto

- Creación del repositorio GitHub.
- Definición de la estructura de carpetas.
- Configuración inicial de MLflow.

## v1.1 - Obtención de datos

- Descarga automática del dataset AMAZON-Products-2023 desde Hugging Face.
- Generación de extracto para análisis.
- Documentación inicial del dataset.

## v1.2 - Limpieza de datos

- Selección de variables relevantes.
- Eliminación de registros sin categoría.
- Eliminación de registros duplicados.
- Validación del dataset limpio.

## v1.3 - Análisis y visualización

- Análisis de distribución de categorías.
- Identificación de categorías poco frecuentes.
- Generación de visualizaciones del dataset.
- Comparación de registros antes y después de la limpieza.

## v1.4 - Entrenamiento y evaluación de modelos

- Preparación de datos para clasificación.
- Vectorización de texto mediante TF-IDF.
- Entrenamiento del modelo Logistic Regression.
- Evaluación mediante Accuracy, Precision, Recall y F1 Score.
- Entrenamiento del modelo Multinomial Naive Bayes.
- Comparación de desempeño entre modelos.
- Optimización de hiperparámetros utilizando GridSearchCV.
- Selección del modelo final Logistic Regression Optimizado.

## v1.5 - MLOps y documentación

- Registro de parámetros y métricas mediante MLflow.
- Registro del modelo final en MLflow.
- Ejecución del servidor de seguimiento de experimentos.
- Elaboración del reporte técnico.
- Integración de evidencias y resultados finales.
