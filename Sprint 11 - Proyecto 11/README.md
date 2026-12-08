# Beta Bank: predicción de abandono de clientes

Un clasificador que mira el perfil y la relación de un cliente con **Beta Bank** (edad, saldo, productos, actividad, país) y estima la probabilidad de que cierre su cuenta pronto. El reto no es el modelo, es el desbalance: solo 1 de cada 5 clientes se va y un modelo mal entrenado puede "acertar" el 80% de las veces sin detectar a ninguno.

## Problema de negocio

Los clientes de Beta Bank se van mes a mes. Al banco le sale más barato retener a un cliente que conseguir uno nuevo, así que necesita saber **a quién llamar antes de que se vaya**. La pregunta es:

> ¿Puede un modelo detectar a los clientes que están por irse con un **F1 de al menos 0.59** en datos que nunca vio?

Los datos son de 10,000 clientes con su historial y una marca de si abandonaron el banco (`Exited`).

## Proceso

| Paso                         | Qué se hizo                                                                                                                             | Herramientas                                        |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1. Carga y examen            | Tipos, nulos (909 en `Tenure`), duplicados y balance de clases (79.63 % se queda / 20.37 % se va)                                       | `pandas`                                            |
| 2. Preprocesamiento          | Quitar identificadores, imputar `Tenure` con la mediana, One-Hot Encoding, división 60/20/20 y escalado ajustado solo con entrenamiento | `get_dummies`, `train_test_split`, `StandardScaler` |
| 3. Línea base                | Modelo constante, regresión logística, árbol y bosque **sin corregir el desbalance**                                                    | `f1_score`, `roc_auc_score`, `confusion_matrix`     |
| 4. Corrección del desbalance | Ponderación de clases, sobremuestreo y submuestreo para los tres modelos; ajuste fino y ajuste del umbral de decisión                   | `class_weight`, `shuffle`, `predict_proba`          |
| 5. Prueba final              | El modelo elegido se evalúa **una sola vez** en prueba: F1, AUC-ROC, matriz de confusión y curva ROC                                    | `roc_curve`, `matplotlib`                           |
| 6. Guardado                  | Modelo y escalador serializados para reutilizarlos sin reentrenar                                                                       | `joblib`                                            |

## Hallazgos

| Modelo (validación)                                                       | F1         | AUC-ROC    |
| ------------------------------------------------------------------------- | ---------- | ---------- |
| **Bosque `class_weight='balanced'` + `min_samples_leaf=2` + umbral 0.52** | **0.5882** | **0.8399** |
| Bosque con ponderación de clases                                          | 0.5831     | 0.8381     |
| Bosque con sobremuestreo (×4)                                             | 0.5800     | —          |
| Bosque sin corregir (línea base)                                          | 0.5652     | 0.8326     |
| Árbol sin corregir                                                        | 0.5229     | 0.8022     |
| Regresión logística sin corregir                                          | 0.2962     | 0.7520     |

- **Meta cumplida en prueba: F1 = 0.6401 y AUC-ROC = 0.8669.** El modelo detecta 289 de los 430 clientes que se fueron (67 %), y 6 de cada 10 alertas son abandonos reales.
- **La exactitud engaña.** Decir "nadie se va" da 0.81 de exactitud y F1 = 0. Por eso la métrica del proyecto es F1, no accuracy.
- **Sin corregir, el mejor modelo dejaba escapar al 55.5 % de los que se iban** (211 de 380 en validación). Corregir el desbalance es lo que hace útil al modelo.
- **Ponderar clases ≈ sobremuestrear > submuestrear.** Las dos primeras dan el mismo resultado; submuestrear tira el 75 % de los clientes que se quedan y el modelo lo nota.
- **La regresión logística no pasa de 0.46** ni corrigiendo el desbalance: la relación entre edad, productos y abandono no es lineal, que es justo lo que capturan los árboles.
- **F1 y AUC-ROC cuentan historias distintas.** AUC mide qué tan bien el modelo ordena a los clientes por riesgo (sin importar el umbral); F1 mide qué tan bien decide con un umbral concreto. Un AUC de 0.87 significa que el modelo sirve como **puntuación de riesgo**, y el umbral se elige según el costo de llamar a un cliente frente al de perderlo.

## Limitaciones

- Una sola división de validación sin estratificar (19.00 % de abandono en validación frente a 21.50 % en prueba). Parte de la mejora de validación a prueba es ruido de la muestra.
- La mediana de `Tenure` se calculó con todo el conjunto antes de dividir: una fuga mínima, aceptada a propósito y documentada.
- Pocas variables y una sola foto en el tiempo: sin historial de transacciones, quejas ni contacto con el banco.
- `Gender` y `Geography` entran al modelo. En un banco real habría que revisar si su uso es aceptable a nivel regulatorio y de equidad.
- El modelo guardado (`.joblib`) solo carga con scikit-learn 1.9.1 o compatible.

## Estructura

```
Sprint 11 - Proyecto 11/
├── README.md                              ← este archivo
├── data/
│   └── Churn.csv                          ← 10,000 clientes de Beta Bank
├── models/
│   ├── beta_bank_random_forest.joblib     ← bosque aleatorio final (scikit-learn 1.9.1)
│   └── beta_bank_scaler.joblib            ← StandardScaler ajustado con entrenamiento
└── notebooks/
    └── P11_beta_bank_churn.ipynb          ← notebook principal (pasos 1 a 6 + conclusión)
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
#    Sprint 11 - Proyecto 11/notebooks/P11_beta_bank_churn.ipynb
```

Para usar el modelo ya entrenado sin volver a entrenarlo:

```python
from joblib import load

model = load('models/beta_bank_random_forest.joblib')
scaler = load('models/beta_bank_scaler.joblib')
THRESHOLD = 0.52  # el umbral no va dentro del .joblib

# features: mismo preprocesamiento del Paso 2 (sin RowNumber, CustomerId y Surname,
# Tenure imputado con 5, get_dummies(drop_first=True) en Geography y Gender)
numeric = ['CreditScore', 'Age', 'Tenure', 'Balance', 'EstimatedSalary', 'NumOfProducts']
features[numeric] = scaler.transform(features[numeric])

churn_risk = model.predict_proba(features)[:, 1]   # puntuación de riesgo de 0 a 1
will_leave = (churn_risk > THRESHOLD).astype(int)  # decisión final
```

---

Proyecto del **Sprint 11 – Aprendizaje supervisado** del bootcamp de Data Science de [TripleTen](https://tripleten.com).
Autor: **Juan Pablo Quintero** · [GitHub](https://github.com/Juancho-00) · [Portafolio](https://juancho-00.github.io)
