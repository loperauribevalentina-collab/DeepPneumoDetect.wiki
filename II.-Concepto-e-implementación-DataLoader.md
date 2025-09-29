# ¿Qué es un DataLoader y para qué sirve?

En PyTorch o TensorFlow, un DataLoader es una herramienta que carga los datos de manera organizada y eficiente para entrenar un modelo.

Permite dividir el dataset en pequeños lotes (batches) para que el modelo no tenga que procesar todos los datos de una sola vez (lo cual sería muy lento y consumiría mucha memoria). También puede mezclar los datos (shuffle) en cada época para que el entrenamiento no aprenda un orden específico. Puede trabajar en paralelo para acelerar la lectura de datos.
En resumen, automatiza el proceso de alimentar los datos al modelo durante el entrenamiento y la validación.
# batch
cishoeir
### num
fihrg