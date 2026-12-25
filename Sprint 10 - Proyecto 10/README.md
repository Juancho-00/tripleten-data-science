# Megaline: recomendación de planes con machine learning

Mi primer modelo de machine learning: un clasificador que mira cómo usa el teléfono un cliente de **Megaline** (llamadas, minutos, mensajes y datos) y le recomienda el plan que le corresponde, **Smart** o **Ultra**.

## Problema de negocio

Megaline tiene muchos clientes que siguen en planes heredados y quiere recomendarlos a sus dos planes nuevos.

> ¿Puede un modelo, solo con el consumo mensual de un cliente, acertar qué plan nuevo le conviene en al menos el **75 %** de los casos?

Los datos son de 3,214 usuarios que ya se cambiaron a Smart o Ultra, así que el modelo aprende de decisiones reales.

## Proceso

| Paso                        | Qué se hizo                                                                                                                                                | Herramientas                 |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| 1. Carga y examen           | Tipos, nulos, duplicados y balance de clases (69 % Smart / 31 % Ultra)                                                                                     | `pandas`                     |
| 2. Segmentación             | Entrenamiento, validación y prueba en proporción 3:1:1 (1,928 / 643 / 643)                                                                                 | `train_test_split`           |
| 3. Investigación de modelos | Árbol de decisión (`max_depth` 1–10), bosque aleatorio (100 combinaciones de `n_estimators` × `max_depth`) y regresión logística, comparados en validación | `scikit-learn`, `matplotlib` |
| 4. Prueba final             | El modelo elegido se evalúa **una sola vez** en prueba y se guarda                                                                                         | `accuracy_score`, `joblib`   |
| 5. Prueba de cordura        | El modelo contra "recomendar siempre Smart" y contra lanzar una moneda                                                                                     | `pandas`, `numpy`            |
| Extra                       | ¿La logística perdía por la escala de los datos? Se repite con datos escalados                                                                             | `StandardScaler`             |

## Hallazgos

| Modelo                                           | Exactitud en validación |
| ------------------------------------------------ | ----------------------- |
| **Bosque aleatorio** (30 árboles, profundidad 9) | **0.8134**              |
| Árbol de decisión (profundidad 3)                | 0.7916                  |
| Regresión logística escalada                     | 0.7403                  |
| Regresión logística                              | 0.7201                  |

- **El bosque aleatorio obtuvo 0.8196 en el conjunto de prueba**: acierta el plan de 82 de cada 100 clientes que nunca observó.

- **Pasa la prueba de cordura.** Recomendar siempre Smart ya da 0.6967 "gratis" por el desbalance de clases, el modelo le gana por **12.29 puntos**. Al azar se obtiene un 50% aproximadamente.

- **Más profundo no es mejor.** El árbol de profundidad 10 acierta el 88% en entrenamiento pero solo el 79% en validación. Me quedé con profundidad 3: casi la misma exactitud, reduciendo coste computacional.

- **Más árboles tampoco.** Desde 30 árboles el bosque se queda en una meseta del 81%, así que más árboles solo cuestan tiempo de cómputo.

- **Escalar ayudó a la logística (+2 puntos), pero no lo suficiente.** La mejora viene de la convergencia: sin escalar, el algoritmo se detiene antes de tiempo, y con una tolerancia más estricta llega al mismo 0.7403. El límite es el modelo: su frontera lineal casi no reconoce a los usuarios Ultra. Separarlos exige combinaciones de umbrales, que es justo lo que hacen los árboles de decisión.

## Limitaciones

- La exactitud es la única métrica del proyecto y no se evaluaron más métricas. Las clases son desbalanceadas.

- Pocas features, no hay costo, ni tiempo del cliente en la CIA ni perfil del cliente.

- El modelo guardado (`.joblib`) solo carga con scikit-learn 1.9.1 o versiones compatibles.

## Estructura

```
Sprint 10 - Proyecto 10/
├── README.md                                   ← este archivo
├── data/
│   └── users_behavior.csv                      ← comportamiento mensual de 3,214 usuarios
├── models/
│   └── megaline_random_forest.joblib           ← bosque aleatorio entrenado (scikit-learn 1.9.1)
└── notebooks/
    └── P10_megaline_recomendacion_planes.ipynb ← notebook principal (pasos 1 a 5 + extra)
```

## Tecnologías

- **Python 3.12**: `pandas`, `numpy`, `scikit-learn 1.9.1`, `matplotlib`, `joblib`
- **Jupyter** (VS Code)
- **Git / GitHub**: control de versiones

## Ejecutar en local

```bash
# 1. Clonar el repositorio
git clone https://github.com/Juancho-00/tripleten-data-science.git
cd tripleten-data-science

# 2. Crear el entorno con todas las dependencias del bootcamp
conda env create -f environment_tripleten.yml
conda activate TripleTen

# 3. Abrir el notebook y ejecutarlo desde la carpeta notebooks/
#    Sprint 10 - Proyecto 10/notebooks/P10_megaline_recomendacion_planes.ipynb
```

Para usar el modelo ya entrenado sin volver a entrenarlo:

```python
from joblib import load

model = load('models/megaline_random_forest.joblib')
model.predict(features)  # columnas: calls, minutes, messages, mb_used
```

---

Proyecto del **Sprint 10 – Introducción al machine learning** del bootcamp de Data Science de [TripleTen](https://tripleten.com).
Autor: **Juan Pablo Quintero** · [GitHub](https://github.com/Juancho-00) · [Portafolio](https://juancho-00.github.io)
