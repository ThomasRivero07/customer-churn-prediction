# Customer Churn Prediction 

## Objetivo
Modelo de clasificación binaria para predecir qué clientes de una
empresa de telecomunicaciones tienen mayor probabilidad de cancelar
el servicio (churn), usando el dataset Telco Customer Churn de Kaggle.

## Resultados del Modelo
| Métrica   | Valor |
|-----------|-------|
| Accuracy  | 83%   |
| ROC-AUC   | 0.81  |
| Precision | 0.80  |
| Recall    | 0.57  |

## Tecnologías Usadas
- Python 3.11
- pandas, NumPy · manipulación de datos
- scikit-learn · modelado (Random Forest, Logistic Regression)
- imbalanced-learn · SMOTE para datos desbalanceados
- matplotlib, seaborn · visualizaciones
- Jupyter Notebook

## Estructura del proyecto
├── data/             # Dataset original
├── notebooks/        # Análisis paso a paso
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_modeling.ipynb
├── src/utils.py      # Funciones auxiliares
└── reports/          # Gráficos exportados

## Cómo ejecutarla
```bash
git clone https://github.com/TUUSUARIO/customer-churn-prediction
cd customer-churn-prediction
pip install -r requirements.txt
jupyter notebook
```

## Insights principales
- Los clientes con contrato mensual tienen 3x más probabilidad de churnar
- El tenure (antigüedad) es el predictor más importante
- Clientes con Fiber Optic sin TechSupport son el segmento de mayor riesgo

## Autor
**Thomas Rivero** — [LinkedIn](https://www.linkedin.com/in/thomas-rivero-6163a4390/) · [Kaggle](https://kaggle.com/thomasrivero)