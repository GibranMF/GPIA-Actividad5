# Entrenamiento de Modelos y Seguimiento con MLflow

## Objetivo

Desarrollar un modelo de clasificación automática de productos utilizando información textual del dataset AMAZON-Products-2023. Para ello se aplicaron técnicas de procesamiento de texto, entrenamiento de modelos de Machine Learning y seguimiento de experimentos mediante MLflow.

---

## Preparación de datos

Antes del entrenamiento se realizaron las siguientes actividades:

- Eliminación de registros con categorías nulas.
- Eliminación de registros duplicados.
- Filtrado de categorías con menos de dos registros.
- Construcción de una variable de texto mediante la concatenación de `title` y `description`.

Dataset final:

- Registros: 91,350
- Categorías: 36

Posteriormente se dividieron los datos en:

- Train: 73,080 registros
- Test: 18,270 registros

Para el procesamiento de texto se utilizó TF-IDF con las siguientes configuraciones:

```python
TfidfVectorizer(
    stop_words="english",
    max_features=5000
)
```

---

## Modelos entrenados

### 1. Logistic Regression

Se utilizó un modelo Logistic Regression como primera alternativa para la clasificación de categorías de productos.

**Configuración**

```python
LogisticRegression(
    max_iter=1000
)
```

**Resultados**

| Métrica | Valor |
|----------|----------|
| Accuracy | 0.8552 |
| Precision | 0.8480 |
| Recall | 0.8552 |
| F1 Score | 0.8473 |

---

### 2. Multinomial Naive Bayes

Como segundo modelo se implementó Multinomial Naive Bayes, ampliamente utilizado para problemas de clasificación de texto.

**Configuración**

```python
MultinomialNB()
```

**Resultados**

| Métrica | Valor |
|----------|----------|
| Accuracy | 0.8116 |
| Precision | 0.8092 |
| Recall | 0.8116 |
| F1 Score | 0.7957 |

---

## Optimización de hiperparámetros

Con el objetivo de mejorar el desempeño del modelo Logistic Regression, se aplicó GridSearchCV.

**Parámetros evaluados**

```python
param_grid = {
    "C": [1, 10]
}
```

**Validación cruzada**

```python
cv = 2
```

**Mejor configuración encontrada**

```python
C = 10
```

**Mejor score**

```text
0.8484811165845649
```
---

## Modelo final seleccionado

Después del proceso de optimización, se reentrenó Logistic Regression utilizando el valor óptimo encontrado.

**Configuración**

```python
LogisticRegression(
    C=10,
    max_iter=1000
)
```

**Resultados finales**

| Métrica | Valor |
|----------|----------|
| Accuracy | 0.8594 |
| Precision | 0.8547 |
| Recall | 0.8594 |
| F1 Score | 0.8557 |
---

## Comparación de resultados

| Modelo | Accuracy | Precision | Recall | F1 Score |
|----------|----------|----------|----------|----------|
| Logistic Regression | 0.8552 | 0.8480 | 0.8552 | 0.8473 |
| Multinomial Naive Bayes | 0.8116 | 0.8092 | 0.8116 | 0.7957 |
| Logistic Regression Optimizado | 0.8594 | 0.8547 | 0.8594 | 0.8557 |

El modelo **Logistic Regression Optimizado** obtuvo el mejor desempeño general en todas las métricas evaluadas, por lo que fue seleccionado como modelo final del proyecto. 

---

# MLflow

## Justificación

MLflow fue incorporado para registrar y organizar los experimentos realizados durante el entrenamiento de modelos. Esto permite llevar control de hiperparámetros, métricas y versiones de los modelos utilizados, facilitando la reproducibilidad de resultados y la trazabilidad de los experimentos. 

---

## Experimento registrado

Nombre del experimento:

```python
Amazon_Product_Classification
```

Modelo registrado:

```python
LogisticRegression
```

Parámetros registrados:

```python
C = 10
max_iter = 1000
```

Métricas registradas:

```python
Accuracy  = 0.8593869731800766
Precision = 0.854707265105579
Recall    = 0.8593869731800766
F1 Score  = 0.8556777081193334
```
---

## Evidencia de ejecución

El experimento fue almacenado correctamente mediante MLflow y posteriormente se inició el servidor local de seguimiento utilizando:

```python
mlflow ui --host 0.0.0.0 --port 5000
```

Durante la ejecución se creó el experimento:

```text
Amazon_Product_Classification
```

y se registraron satisfactoriamente los parámetros, métricas y modelo final para su monitoreo y consulta posterior. 【1-ff66fa】

---

## Conclusión

El proceso de entrenamiento permitió comparar diferentes algoritmos de clasificación y aplicar optimización de hiperparámetros para mejorar el desempeño del modelo. La combinación de TF-IDF y Logistic Regression optimizada obtuvo los mejores resultados, alcanzando un Accuracy de 85.94% y un F1 Score de 85.57%.

Además, el uso de MLflow facilitó el seguimiento de experimentos y la gestión de resultados, incorporando prácticas básicas de MLOps para asegurar la trazabilidad y reproducibilidad del proyecto. 
