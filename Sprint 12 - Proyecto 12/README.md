# OilyGiant: dónde abrir 200 pozos de petróleo

Tres regiones, 100 millones de dólares y una sola oportunidad de elegir bien. Entrené un modelo por región para predecir las reservas de cada pozo y usé *bootstrapping* para medir cuánto se puede ganar y con qué probabilidad se pierde. El giro: la región que más promete a primera vista no es la que recomiendo.

## Problema de negocio

**OilyGiant** quiere abrir 200 pozos nuevos en una sola región. Explora 500 puntos, elige los 200 mejores y paga 500,000 USD por cada uno. La pregunta es:

> ¿Qué región da el **mayor beneficio promedio** con un **riesgo de pérdidas menor al 2.5%**?

Los datos son de 300,000 pozos, 100,000 por región, con tres características (`f0`, `f1`, `f2`) y su volumen de reservas en miles de barriles (`product`). Cada unidad deja 4,500 USD de ingresos.

## Proceso

| Paso | Qué se hizo | Herramientas |
| --- | --- | --- |
| 1. Carga y preparación | Revisión de tipos, ausentes y duplicados. Excluí los `id` repetidos con valores contradictorios (36 filas en total) | `pandas` |
| 2. Modelo por región | Una función entrena y evalúa una regresión lineal por región, con división 75:25, frente a un modelo constante | `LinearRegression`, `mean_squared_error` |
| 3. Preparación de la ganancia | Punto de equilibrio por pozo y comparación con la media de cada región | `pandas`, `matplotlib` |
| 4. Ganancia de los 200 mejores | Los pozos se ordenan por la predicción y la ganancia se calcula con las reservas reales | `calculate_profit()` |
| 5. Riesgo | 1,000 simulaciones de 500 pozos por región: beneficio promedio, intervalo del 95% y riesgo de pérdidas | `RandomState`, `sample`, `quantile` |
| 6. Guardado | Modelo ganador serializado para reutilizarlo sin reentrenar | `joblib` |

## Hallazgos

| Región | RMSE | Ganancia de los 200 mejores (M USD) | Beneficio promedio (M USD) | IC del 95% (M USD) | Riesgo de pérdidas |
| --- | --- | --- | --- | --- | --- |
| 0 | 37.76 | 33.02 | 4.06 | -1.21 a 9.24 | 7.20% |
| **1** | **0.89** | **24.15** | **4.79** | **0.65 a 8.62** | **0.50%** |
| 2 | 40.13 | 21.04 | 3.63 | -2.06 a 8.62 | 9.00% |

- **Recomendación: la región 1.** Es la única que cumple el límite de riesgo y también la de mayor beneficio promedio.
- **Perforar al azar es perder dinero.** Un pozo necesita 111.11 unidades para recuperar su costo y ninguna región llega a esa media (92.50, 68.82 y 95.00).
- **La región con menos petróleo gana.** Su modelo casi no se equivoca y elige bien los pozos. En las otras dos, el error deja entrar pozos poco rentables.
- **Mirar solo los mejores pozos engaña.** Con los 200 mejores de unos 25,000 gana la región 0, con 33.02 millones. Al elegir entre 500, como hará la empresa, su beneficio promedio baja a 4.06 millones y su riesgo queda en 7.20%.

## Limitaciones

- **Todo depende de `f2`.** En la región 1 tiene una correlación de 0.9994 con las reservas. Si se calculó a partir de ellas o no se conoce antes de perforar, hay fuga de datos y el modelo no serviría en la práctica. Es lo primero que confirmaría con geología.
- En la región 1, las reservas solo toman 12 valores distintos entre 100,000 pozos.
- El riesgo sale de una sola división de los datos y una sola semilla: es una estimación, no un valor exacto.
- El precio del petróleo y el costo por pozo son fijos. No hay escenarios de sobrecostos ni de caída de precios.
- Los datos son sintéticos: el valor del proyecto está en el método, no en la región.

## Estructura

```
Sprint 12 - Proyecto 12/
├── README.md                                          ← este archivo
├── data/
│   ├── geo_data_0.csv                                 ← 100,000 pozos de la región 0
│   ├── geo_data_1.csv                                 ← 100,000 pozos de la región 1
│   └── geo_data_2.csv                                 ← 100,000 pozos de la región 2
├── models/
│   └── oilygiant_region_1_linear_regression.joblib    ← modelo de la región 1 (scikit-learn 1.9.1)
└── notebooks/
    └── P12_oilygiant_seleccion_region.ipynb           ← notebook principal (pasos 1 a 6 + conclusión)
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
#    Sprint 12 - Proyecto 12/notebooks/P12_oilygiant_seleccion_region.ipynb
```

Para usar el modelo de la región 1 sin volver a entrenarlo, desde la carpeta `Sprint 12 - Proyecto 12/`:

```python
import pandas as pd
from joblib import load

model = load('models/oilygiant_region_1_linear_regression.joblib')

# Las características van en su escala original y en este orden
wells = pd.read_csv('data/geo_data_1.csv')[['f0', 'f1', 'f2']]
predicted_reserves = model.predict(wells)   # miles de barriles por pozo
```

---

Proyecto del **Sprint 12 – Aprendizaje automático** del bootcamp de Data Science de [TripleTen](https://tripleten.com).
Autor: **Juan Pablo Quintero** · [GitHub](https://github.com/Juancho-00) · [Portafolio](https://juancho-00.github.io)
