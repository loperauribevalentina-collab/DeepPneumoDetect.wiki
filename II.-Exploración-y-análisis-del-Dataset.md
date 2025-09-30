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

# ¿Cuál fue el preprocesamiento desarrolado?

En el entrenamiento, se implementó data augmentation exclusivamente sobre la clase NORMAL (rotaciones, volteos, cambios de brillo, etc.).De esta forma, aunque la cantidad de imágenes no aumentó físicamente, el modelo ve variaciones diferentes de las imágenes minoritarias en cada epoch, reduciendo el sesgo hacia la clase mayoritaria.

En los conjuntos de validación (Val) y prueba (Test) no se aplicó data augmentation porque su función es medir el rendimiento real del modelo sobre datos que no ha visto antes. Si se usara augmentation en estos conjuntos, las imágenes se alterarían y los resultados no reflejarían el desempeño del modelo en condiciones reales. Por eso, tanto Val como Test solo fueron normalizados (ajustados en tamaño y escala de píxeles), sin modificaciones adicionales.

Como conclusión:

Train = sí augmentation (para aprender mejor y balancear).

Val y Test = solo normalización (para evaluar de forma justa y realista).
