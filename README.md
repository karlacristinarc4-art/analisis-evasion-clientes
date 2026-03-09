# Predicción de Cancelación de Clientes (Churn)

## Introducción

Este proyecto forma parte del análisis de datos de **Telecom X**, una empresa de telecomunicaciones que enfrenta una alta tasa de cancelación de clientes.

El objetivo de este proyecto es desarrollar modelos de **Machine Learning** capaces de predecir qué clientes tienen mayor probabilidad de cancelar su servicio. Con esta información, la empresa puede anticiparse al problema y aplicar estrategias para mejorar la retención de clientes.

---

## Objetivo del Proyecto

El objetivo principal es **predecir la cancelación de clientes (churn)** utilizando diferentes variables relacionadas con el comportamiento del cliente y los servicios contratados.

Para lograrlo, se construye un pipeline de análisis que incluye:

* Preparación y limpieza de los datos
* Codificación de variables categóricas
* Normalización de variables numéricas
* Entrenamiento de modelos de clasificación
* Evaluación del rendimiento de los modelos
* Interpretación de los factores que influyen en la cancelación

---

## Estructura del Proyecto

```
churn-prediction
│
├── churn_prediction.ipynb
├── data/
│   └── telecom_churn.csv
├── visualizations/
│   └── feature_importance.png
└── README.md
```

**churn_prediction.ipynb**
Notebook principal que contiene todo el proceso de preparación de datos, modelado y evaluación.

**data/**
Carpeta que contiene el dataset utilizado para entrenar los modelos.

**visualizations/**
Carpeta que puede contener gráficos generados durante el análisis.

---

## Preparación de los Datos

### Clasificación de Variables

Las variables del dataset se clasificaron en dos tipos:

**Variables categóricas**

* Género
* Tipo de contrato
* Servicios adicionales
* Método de pago

**Variables numéricas**

* Cargos mensuales
* Cargos totales
* Tiempo de permanencia del cliente

---

### Codificación de Variables

Las variables categóricas fueron convertidas a valores numéricos mediante técnicas de codificación, permitiendo que los algoritmos de Machine Learning puedan procesarlas correctamente.

---

### Normalización de Datos

Las variables numéricas fueron normalizadas utilizando **StandardScaler** para asegurar que todas las variables tengan una escala similar durante el entrenamiento de los modelos.

---

### División del Dataset

El dataset se dividió en:

* **80% datos de entrenamiento**
* **20% datos de prueba**

Esto permite evaluar el rendimiento de los modelos con datos que no fueron utilizados durante el entrenamiento.

---

## Modelos Utilizados

Se entrenaron varios modelos de clasificación para predecir el churn:

* Regresión Logística
* Árbol de Decisión
* Random Forest

Estos modelos permiten identificar patrones en los datos y estimar la probabilidad de cancelación de cada cliente.

---

## Evaluación de los Modelos

Para evaluar el rendimiento de los modelos se utilizaron métricas como:

* Accuracy
* Precision
* Recall
* F1-score
* Matriz de confusión

Estas métricas permiten medir qué tan bien los modelos predicen la cancelación de clientes.

---

## Importancia de Variables

Se analizó la importancia de las variables para identificar cuáles factores influyen más en la cancelación de clientes.

Entre las variables más relevantes se encuentran:

* Tipo de contrato
* Cargos mensuales
* Tiempo de permanencia del cliente
* Servicios adicionales contratados

---

## Instrucciones para Ejecutar el Proyecto

### 1. Instalar las bibliotecas necesarias

```
pip install pandas
pip install numpy
pip install matplotlib
pip install seaborn
pip install scikit-learn
```

### 2. Abrir el notebook

Abrir el archivo:

```
churn_prediction.ipynb
```

El proyecto puede ejecutarse en:

* Google Colab
* Jupyter Notebook

---

### 3. Cargar el dataset

Asegurarse de que el archivo CSV esté ubicado en:

```
data/telecom_churn.csv
```

Luego ejecutar las celdas del notebook en orden.

---

## Conclusión

El uso de modelos de Machine Learning permite identificar clientes con mayor probabilidad de cancelar el servicio.

Los resultados del análisis muestran que variables como el **tipo de contrato, los cargos mensuales y el tiempo de permanencia del cliente** tienen una influencia significativa en la probabilidad de churn.

Estos insights pueden ayudar a Telecom X a implementar estrategias de retención más efectivas y reducir la tasa de cancelación de clientes.
