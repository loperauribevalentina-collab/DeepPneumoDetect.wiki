# Distribución de los datos

<img width="436" height="150" alt="image" src="https://github.com/user-attachments/assets/d08795a1-9a7e-40dd-9eab-3a92becd4ca1" />

Las clases que el modelo está intentando distinguir se codifican numéricamente, según se indica al final:

Clase 0: NORMAL (Radiografías de tórax sin neumonía).
Clase 1: PNEUMONIA (Radiografías de tórax con neumonía).

<img width="1622" height="363" alt="image" src="https://github.com/user-attachments/assets/fd7cd62e-a81b-4bb1-bd92-e1b03d22872e" />

# Análisis exploratorio
## A. Conjunto de Entrenamiento (Train)
El conjunto de entrenamiento está desbalanceado. Hay 3,875 casos de Neumonía (Clase 1) frente a 1,341 casos Normales (Clase 0).
Esto implica que el modelo estará expuesto a casi 3 veces más ejemplos de Neumonía que de Normal, lo que puede llevar a un sesgo a favor de predecir la Clase 1. Se deberán aplicar técnicas de manejo de desbalance de clases.

## B. Conjunto de Validación (Val)
El conjunto de validación es extremadamente pequeño (solo 16 muestras) y está perfectamente balanceado (8 vs. 8).
Esto implica que este conjunto es insuficiente para una validación robusta y las métricas obtenidas con él pueden ser poco confiables o no generalizables. Un conjunto de validación tan pequeño es una limitación metodológica.

## C. Conjunto de Prueba (Test)
El conjunto de prueba tiene un tamaño razonable (624 muestras) y, aunque está algo desbalanceado (390 vs. 234), es mucho menos que el conjunto de entrenamiento.
Las métricas de rendimiento final deben ser interpretadas cuidadosamente, pero el desbalance es manejable. Este conjunto se utilizará para obtener la estimación final e imparcial del rendimiento del modelo.

# ¿Cuál fue el preprocesamiento desarrollado?

En el entrenamiento, se implementó aumento de datos exclusivamente sobre la clase NORMAL (rotaciones, volteos horizontales, cambios leves de brillo, entre otros). Este procedimiento tuvo como objetivo reducir el desbalance de clases existente frente a las imágenes de neumonía, que suelen ser mucho más numerosas.
Aunque la cantidad total de imágenes no se incrementó significativamente, el modelo fue expuesto a variaciones sintéticas y más diversas de la clase minoritaria en cada época, lo cual contribuyó a disminuir el sesgo de aprendizaje hacia la clase mayoritaria y a mejorar la capacidad de generalización.

En los conjuntos de validación (Val) y prueba (Test) no se aplicó ningún tipo de aumento de datos, ya que su propósito es medir el desempeño real del modelo sobre imágenes que no ha visto durante el entrenamiento. Si se alteraran estas imágenes, los resultados dejarían de reflejar la capacidad real del modelo en escenarios clínicos o de diagnóstico.
Por ello, tanto Val como Test fueron sometidos únicamente a procesos de normalización y estandarización

## Balanceo y muestreo de clases

Dado que la base de datos Chest X-Ray (Pneumonia) presenta un número significativamente mayor de imágenes de neumonía respecto a las normales, se emplearon estrategias para mitigar este desbalance.
En particular, se calculó un peso por clase mediante class_weight y se utilizó un muestreador ponderado (WeightedRandomSampler) que permite equilibrar la representación de ambas clases en cada lote de entrenamiento.
De esta manera, cada mini-lote de imágenes mantiene una proporción más justa entre clases, lo que evita que la red se incline hacia la detección preferente de neumonía.