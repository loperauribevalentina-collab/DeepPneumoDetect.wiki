# ¿Qué es un DataLoader y para qué sirve?

En PyTorch o TensorFlow, un DataLoader es una herramienta que carga los datos de manera organizada y eficiente para entrenar un modelo.

Permite dividir el dataset en pequeños lotes (batches) para que el modelo no tenga que procesar todos los datos de una sola vez (lo cual sería muy lento y consumiría mucha memoria). También puede mezclar los datos (shuffle) en cada época para que el entrenamiento no aprenda un orden específico. Puede trabajar en paralelo para acelerar la lectura de datos.
En resumen, automatiza el proceso de alimentar los datos al modelo durante el entrenamiento y la validación.

<img width="800" height="480" alt="image" src="https://github.com/user-attachments/assets/b9c74b0e-9573-46ac-b4ad-acd8ee95437f" />

# ¿Cuál es la relación entre batch_size, DataLoader y la optimización?
Se basa en cómo se dividen y procesan los datos durante el entrenamiento de un modelo.

**Batch_size** es la cantidad de muestras que se envían juntas en cada iteración. Un batch pequeño permite más actualizaciones de los pesos por época, favoreciendo una mayor capacidad de generalización y menor uso de memoria, pero introduce más ruido en el cálculo del gradiente, lo que puede hacer el entrenamiento menos estable. En cambio, un batch grande reduce el ruido, produce gradientes más precisos y un entrenamiento más suave y estable, pero requiere más memoria y puede converger a mínimos menos generalizables.

**DataLoader** es el encargado de tomar el dataset y dividirlo en lotes según el batch_size, entregándolos de forma eficiente al modelo. Además, puede barajar los datos (shuffle), cargarlos en paralelo (num_workers) y optimizar la velocidad de lectura.

En la **optimización**, el tamaño del lote influye directamente en el número de pasos de actualización por época:

_Lotes pequeños_ → más pasos de optimización, aprendizaje más dinámico, pero más lento por época.

_Lotes grandes_ → menos pasos de optimización, entrenamiento más rápido por época, pero con menor frecuencia de ajustes.

En resumen, el DataLoader usa el batch_size para decidir cuántas muestras entregar en cada iteración, lo que impacta la estabilidad, velocidad y capacidad de generalización del modelo durante el proceso de optimización.
