# Machine Learning en Bolsa: 3 modelos para predecir movimientos de acciones

Proyecto realizado en Google Colab para comparar tres modelos de clasificación aplicados a series temporales financieras.

## Objetivo
Analizar si es posible anticipar si el precio de una acción subirá o bajará en horizontes de **1, 3 y 5 días**, utilizando datos históricos de mercado y variables técnicas sencillas.

## Empresas analizadas
- AAPL
- MSFT
- GOOGL
- AMZN
- TSLA

## Modelos comparados
- Regresión Logística
- Árbol de Decisión
- Random Forest

## Variables utilizadas
El notebook trabaja con estas columnas:
- Open
- High
- Low
- Close
- Volume
- MA5
- MA10

Además, genera variables objetivo para distintos horizontes:
- `Target_H1`
- `Target_H3`
- `Target_H5`

## Flujo del proyecto
1. Descarga de datos históricos con `yfinance`
2. Limpieza y creación de variables
3. Construcción de horizontes temporales
4. División en train/test
5. Optimización básica de hiperparámetros
6. Entrenamiento y evaluación de modelos
7. Visualización de resultados y matrices de confusión

## Resultados destacados
- **Random Forest** fue el modelo más consistente en varios tickers y horizontes.
- En varios casos, el horizonte de **5 días** ofreció resultados más estables que 1 día.
- Un resultado destacado del notebook es **TSLA en H1 con Regresión Logística**, con un **F1-Score de 0.8291**.
- Para **AAPL en H5**, **Random Forest** obtuvo un **F1-Score de 0.7492**.

## Estructura del repositorio
```bash
.
├── machine_learning_bolsa_3_modelos.ipynb
├── requirements.txt
├── .gitignore
└── data/
    └── AAPL_fundamentals_test.csv
```

## Cómo ejecutar el proyecto
### Opción 1: Google Colab
1. Sube el notebook a Colab.
2. Ejecuta las celdas en orden.
3. Instala dependencias si Colab lo solicita.

### Opción 2: Entorno local
```bash
pip install -r requirements.txt
jupyter notebook
```
Luego abre el archivo `machine_learning_bolsa_3_modelos.ipynb`.

## Requisitos
Las librerías principales del proyecto son:
- pandas
- numpy
- yfinance
- matplotlib
- seaborn
- scikit-learn
- jupyter

## Limitaciones
- El proyecto tiene un enfoque educativo y comparativo.
- En series temporales financieras, una división aleatoria train/test puede no reflejar un escenario real de predicción futura.
- Los resultados no deben interpretarse como recomendación de inversión.

## Autor
Proyecto preparado para publicación en GitHub a partir de un notebook de Google Colab.
