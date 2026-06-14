# Proyecto 2
## Análisis de churn bancario (10k clientes)
Es un dataset público de Maven Analytics — "Bank Customer Churn".
Esta compuesto por variables demográficas, financieras y de comportamiento.
Análisis orientado a responder cuatro preguntas de negocio: perfil demográfico y financiero del cliente que abandona, variables con mayor poder predictivo de churn, capacidad de predicción del modelo y combinación de variables que define el perfil de mayor riesgo.

## Metodología
-  Unificación de las dos páginas del dataset en un único archivo 

-  Exploración inicial 

-  Limpieza: corrección de duplicados, nulos, unificación de categorías e imputaciones 

-  Exportación del dataset limpio 

-  EDA profundo con visualizaciones de distribuciones 

-  Tests de significancia estadística para selección de variables 

-  Construcción del modelo predictivo de clasificación 

-  Presentación de resultados en Power BI

## Tecnologías usadas
- Python

- Power BI


## Capturas
![Dashboard](images/pagina_1.jpg)
![Dashboard](images/pagina_2.jpg)

## Estructura de repositorio
```
proyecto_2/
├── README.md
├── dashboard/
│   └── proyecto_2.pbix
├── data/
│   ├── processed/
│   │   ├── Bank_Churn_DR.csv
│   │   └── Bank_Churn_Final.csv
│   └── raw/
│       └── Bank_Churn_Messy.xlsx
├── docs/
│   └── Bank_Churn_Data_Dictionary.csv
├── images/
│   ├── pagina_1.jpg
│   └── pagina_2.jpg
├── notebooks/
│   ├── analisis_exploratorio.ipynb
│   └── exploracion_limpieza.ipynb
└── outputs/
    ├── classification_report.csv
    ├── confusion_matrix.csv
    └── roc_curve.png
```