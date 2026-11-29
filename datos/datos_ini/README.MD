# Dataset Inicial

## Fuente

**Hugging Face**  
Dataset: `milistu/AMAZON-Products-2023`

## Información General

| Métrica | Valor |
|----------|----------:|
| Registros totales | 117,243 |
| Número de categorías | 37 |
| Registros Automotive | 5,980 |

## Columnas Disponibles

- parent_asin
- date_first_available
- title
- description
- filename
- main_category
- categories
- store
- average_rating
- rating_number
- price
- features
- details
- embeddings
- image
- __index_level_0__

## Variables Seleccionadas

Para el desarrollo del proyecto se seleccionaron las siguientes variables:

| Variable | Descripción |
|-----------|-------------|
| title | Título del producto |
| description | Descripción del producto |
| main_category | Categoría principal del producto |

Estas variables fueron seleccionadas debido a que permiten construir un problema de clasificación de texto donde el modelo aprende a predecir la categoría de un producto a partir de su información descriptiva.

## Calidad Inicial de los Datos

| Métrica | Resultado |
|----------|----------:|
| Nulos en `title` | 0 |
| Nulos en `description` | 0 |
| Nulos en `main_category` | 24,805 |
| Registros duplicados | 1,209 |

## Top 10 Categorías

| Categoría | Registros |
|------------|----------:|
| AMAZON FASHION | 36,460 |
| Amazon Home | 13,874 |
| Tools & Home Improvement | 7,945 |
| Automotive | 5,980 |
| Cell Phones & Accessories | 3,471 |
| Health & Personal Care | 3,416 |
| All Electronics | 3,136 |
| Sports & Outdoors | 2,942 |
| Office Products | 2,925 |
| Industrial & Scientific | 2,460 |

## Observaciones Iniciales

- El dataset presenta una cantidad considerable de registros sin categoría asignada (`main_category`).
- Existen registros duplicados que requieren depuración antes del entrenamiento de los modelos.
- La información textual contenida en `title` y `description` está completa y será utilizada como fuente principal para el proceso de clasificación.
- La categoría **Automotive** contiene una cantidad representativa de registros y mantiene relación con el contexto del proyecto desarrollado.
