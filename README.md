# House Price Prediction — Kaggle

Modelo de predicción de precios de propiedades residenciales sobre el dataset clásico de Kaggle con **más de 80 features**. Dos enfoques complementarios: regresión y clasificación.

## Objetivo

Predecir el precio de venta (`SalePrice`) de propiedades residenciales usando:
1. **Regresión** — valor exacto en USD
2. **Clasificación** — categoría de precio (Low / Medium / High) con **84% de accuracy**

## Técnicas aplicadas

| Técnica | Herramienta | Detalle |
|---|---|---|
| Regresión | RandomForestRegressor | Pipeline con preprocessing |
| Clasificación | RandomForestClassifier | 3 categorías de precio, 84% accuracy |
| Imputación | SimpleImputer | Media para numéricos, moda para categóricos |
| Encoding | OneHotEncoder | Variables categóricas |
| Estandarización | StandardScaler | Features numéricos |
| Evaluación | MSE, Accuracy, Confusion Matrix | Ambos modelos |

## Dataset

- **Fuente:** [Kaggle — House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)
- **Train:** 1.460 propiedades
- **Test:** 1.459 propiedades
- **Features:** 80+ variables (área, calidad, garage, sótano, año, zona, etc.)
- **Target:** `SalePrice` (precio de venta en USD)

## Resultados

| Modelo | Métrica | Resultado |
|---|---|---|
| RandomForestRegressor | MSE | 835.834.831 |
| RandomForestClassifier | Accuracy | **84%** |

## Features más relevantes

- `OverallQual` — Calidad general de la construcción
- `GrLivArea` — Área habitable sobre el suelo
- `GarageCars` — Capacidad del garage
- `TotalBsmtSF` — Área total del sótano

## Stack

```
Python · Scikit-learn · Pandas · NumPy · Matplotlib · Seaborn · RandomForest · Pipeline
```

## Estructura

```
house-price-prediction/
├── SPRINT 2A.ipynb    # Análisis completo
├── Dataset/
│   ├── train.csv
│   ├── test.csv
│   └── data_description.txt
└── README.md
```

---

**Autor:** Santiago Aragon — [Portfolio](https://santiagomalak.is-a.dev) · [LinkedIn](https://linkedin.com/in/santiago-aragon-malak)
