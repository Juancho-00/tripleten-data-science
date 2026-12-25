# TripleTen Data Science Bootcamp

Mis proyectos del bootcamp de **Data Science de TripleTen**, del primer `strip()` a modelos de machine learning que predicen qué clientes se van.

Cada proyecto parte de una pregunta de negocio real (qué plan deja más dinero, dónde poner la publicidad, qué afecta la duración de un viaje) y termina en una respuesta con números y una recomendación, no solo en un notebook que corre.

**Autor:** Juan Pablo Quintero · [GitHub](https://github.com/Juancho-00) · [Portafolio](https://juancho-00.github.io)

## Proyectos

| # | Proyecto | La pregunta | Temas | Stack |
|---|---|---|---|---|
| 01 | [Store 1: limpieza de clientes](<./Sprint 01 - Proyecto 01>) | ¿Está la base lista para un programa de fidelización? | Limpieza de texto, tipos de datos | Python |
| 02 | [Store 1: segmentación](<./Sprint 02 - Proyecto 02>) | ¿Quiénes son los clientes jóvenes que más gastan? | Funciones, bucles, segmentación | Python |
| 03 | [¿Ciudad o día?](<./Sprint 03 - Proyecto 03>) | ¿Qué cambia más el consumo de música: la ciudad o el día? | Valores ausentes, duplicados implícitos | pandas |
| 04 | [Instacart](<./Sprint 04 - Proyecto 04>) | ¿Qué, cuándo y qué vuelve a comprar la gente? | Diagnóstico de nulos, EDA | pandas, matplotlib |
| 05 | [Megaline](<./Sprint 05 - Proyecto 05>) | ¿Qué plan prepago genera más ingresos? | Estadística, prueba de hipótesis | pandas, SciPy |
| 06 | [Ice: videojuegos](<./Sprint 06 - Proyecto 06>) | ¿En qué juegos invertir la campaña de 2017? | EDA, análisis por región, hipótesis | pandas, seaborn, SciPy |
| 07 | [Vehicles Dashboard](<./Sprint 07 - Proyecto 07>) | ¿Cómo explorar un mercado de autos usados sin abrir un notebook? | App web, despliegue · [App en vivo](https://vehicles-dashboard-jpq.onrender.com) | Streamlit, Plotly, Render |
| 08 | [Zuber: taxis en Chicago](<./Sprint 08 - Proyecto 08>) | ¿Los sábados lluviosos alargan el viaje al aeropuerto? | Web scraping, SQL, prueba de hipótesis | BeautifulSoup, PostgreSQL, SciPy |
| 09 | [Marca profesional](<./Sprint 09 - Proyecto 09>) | ¿Cómo se convierte lo que sé hacer en una candidatura clara? | CV, carta de presentación, LinkedIn · [Portafolio](https://juancho-00.github.io) | Word, Notion, GitHub Pages |
| 10 | [Megaline: recomendación de planes](<./Sprint 10 - Proyecto 10>) | ¿Puede un modelo recomendar Smart o Ultra solo con el consumo del cliente? | Clasificación, ajuste de hiperparámetros, prueba de cordura | scikit-learn, joblib |
| 11 | [Beta Bank: abandono de clientes](<./Sprint 11 - Proyecto 11>) | ¿Puede un modelo anticipar qué clientes están por dejar el banco? | Clases desbalanceadas, F1, AUC-ROC, class_weight, sobremuestreo, umbral | scikit-learn, joblib |
| 12 | [OilyGiant: dónde perforar](<./Sprint 12 - Proyecto 12>) | ¿En qué región conviene abrir 200 pozos sin arriesgar la inversión? | Regresión lineal, ganancia, bootstrapping, riesgo de pérdidas | scikit-learn, NumPy, joblib |

## Entorno

Todos los proyectos corren en un único entorno conda, definido en [`environment_tripleten.yml`](environment_tripleten.yml):

```bash
conda env create -f environment_tripleten.yml
conda activate TripleTen
```

## Estructura

```
tripleten-data-science/
├── environment_tripleten.yml
├── Sprint 01 - Proyecto 01/  ← Python básico
├── Sprint 02 - Proyecto 02/  ← Python básico (funciones)
├── Sprint 03 - Proyecto 03/  ← Data wrangling
├── Sprint 04 - Proyecto 04/  ← Data wrangling +
├── Sprint 05 - Proyecto 05/  ← Análisis estadístico
├── Sprint 06 - Proyecto 06/  ← Proyecto integrado (Módulo 1)
├── Sprint 07 - Proyecto 07/  ← Desarrollo de software (app web)
├── Sprint 08 - Proyecto 08/  ← SQL
├── Sprint 09 - Proyecto 09/  ← Preparación de carrera
├── Sprint 10 - Proyecto 10/  ← Introducción al machine learning
├── Sprint 11 - Proyecto 11/  ← Aprendizaje supervisado
└── Sprint 12 - Proyecto 12/  ← Aprendizaje automático en los negocios
```

Cada carpeta tiene su propio `README.md` con el problema, los hallazgos y las decisiones que tomé en el camino.
