# Limpieza de Datos

## Objetivo

El objetivo de esta etapa fue garantizar la calidad y consistencia de la información antes del entrenamiento de los modelos de Machine Learning. Para ello se identificaron y corrigieron problemas relacionados con valores faltantes y registros duplicados dentro del conjunto de datos.

## Selección de Variables

El dataset original contiene 16 columnas con información relacionada con productos de Amazon. Para el desarrollo de este proyecto se seleccionaron únicamente las siguientes variables:

- `title`
- `description`
- `main_category`

La selección se realizó debido a que el problema planteado consiste en clasificar productos a partir de información textual. Las variables `title` y `description` contienen la información descriptiva necesaria para construir las características de entrada del modelo, mientras que `main_category` representa la categoría que el algoritmo deberá predecir.

Las demás columnas fueron descartadas debido a que no aportan valor directo al objetivo de clasificación planteado.

## Problemática Detectada

Durante el análisis inicial del dataset se identificaron los siguientes problemas de calidad:

| Problema | Cantidad |
|-----------|---------:|
| Registros totales | 117,243 |
| Valores nulos en `main_category` | 24,805 |
| Duplicados | 1,209 |

Los valores nulos encontrados en `main_category` impiden utilizar dichos registros en un problema de clasificación supervisada, ya que no existe una etiqueta objetivo asociada.

Por otra parte, la existencia de registros duplicados puede introducir sesgos durante el entrenamiento, generando una representación excesiva de ciertos productos dentro del conjunto de datos.

## Acciones Realizadas

Se aplicaron las siguientes transformaciones:

1. Conservación exclusiva de las variables:
   - `title`
   - `description`
   - `main_category`

2. Eliminación de registros sin categoría asignada (`main_category` nulo).

3. Eliminación de registros duplicados considerando la combinación de:
   - `title`
   - `description`
   - `main_category`

## Resultados

## Validación del Dataset Limpio

Una vez concluido el proceso de limpieza, se realizó una validación del conjunto de datos resultante con el objetivo de verificar la eliminación de valores nulos y registros duplicados.

### Resultados de la validación

| Métrica | Resultado |
|----------|----------:|
| Registros finales | 91,351 |
| Valores nulos en `title` | 0 |
| Valores nulos en `description` | 0 |
| Valores nulos en `main_category` | 0 |
| Duplicados | 0 |
| Número de categorías | 37 |

### Top 10 categorías

| Categoría | Registros |
|------------|----------:|
| AMAZON FASHION | 35,719 |
| Amazon Home | 13,810 |
| Tools & Home Improvement | 7,906 |
| Automotive | 5,963 |
| Cell Phones & Accessories | 3,455 |
| Health & Personal Care | 3,382 |
| All Electronics | 3,117 |
| Office Products | 2,920 |
| Sports & Outdoors | 2,899 |
| Industrial & Scientific | 2,448 |

### Conclusiones

- No existen valores nulos en las variables seleccionadas para el proyecto.
- No existen registros duplicados después del proceso de depuración.
- Se conservaron 37 categorías distintas de productos.
- La categoría **Automotive** mantiene una representación importante dentro del conjunto de datos con 5,963 registros.
- El dataset final queda preparado para las etapas de análisis exploratorio, transformación de texto y entrenamiento de modelos de Machine Learning.

