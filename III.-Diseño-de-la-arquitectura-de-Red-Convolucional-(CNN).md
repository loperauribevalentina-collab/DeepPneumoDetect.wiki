Las redes neuronales convolucionales (CNN) son un tipo de red profunda especialmente diseñadas para procesar imágenes. Su capacidad para detectar patrones espaciales y características jerárquicas las hace ideales para aplicaciones en imágenes médicas, donde identificar anomalías, tejidos específicos o lesiones es fundamental. A continuación, se presentan algunas de las arquitecturas más utilizadas en este campo, explicadas de manera sencilla:

<img width="708" height="353" alt="image" src="https://github.com/user-attachments/assets/acb9f336-8ed5-43f9-884d-006773b2a694" />


## LeNet
LeNet es una de las primeras redes convolucionales desarrolladas, diseñada originalmente para reconocer dígitos manuscritos. Su arquitectura es simple, con unas pocas capas convolucionales seguidas de capas de pooling y capas completamente conectadas al final. En imágenes médicas, LeNet puede utilizarse para tareas básicas de clasificación, como detectar anomalías simples en radiografías o segmentar estructuras pequeñas, gracias a su bajo requerimiento de recursos y su facilidad de entrenamiento.

## VGG
VGG es una arquitectura más profunda que LeNet, caracterizada por usar bloques de capas convolucionales de 3×3 y capas de pooling para reducir la dimensión de la imagen progresivamente. Su fuerza radica en la simplicidad y uniformidad de sus bloques, lo que facilita la extracción de características complejas. En imágenes médicas, VGG se utiliza para clasificaciones más detalladas, como diferenciar tipos de tumores o detectar lesiones finas, donde se necesita captar patrones sutiles en las imágenes.

## MobileNetV2

MobileNetV2 es una arquitectura optimizada para dispositivos con recursos limitados, como teléfonos móviles o equipos médicos portátiles. Utiliza convoluciones separables en profundidad (depthwise separable convolutions) y bloques residuales invertidos, lo que reduce drásticamente el número de parámetros y operaciones sin perder precisión.
En el ámbito médico, MobileNetV2 es ideal para aplicaciones donde se requiere análisis en tiempo real o con bajo consumo computacional, como la detección rápida de anomalías en imágenes de ultrasonido, el monitoreo con cámaras portátiles o el diagnóstico asistido en entornos con hardware limitado.

## ResNet
ResNet introduce la idea de “residual connections” o conexiones de salto, que permiten que la información se transfiera directamente a capas posteriores, evitando el problema de degradación en redes muy profundas. Esto permite construir redes muy profundas sin perder precisión. En el ámbito médico, ResNet es muy útil para clasificaciones complejas y diagnósticos automatizados en imágenes de alta resolución, como resonancias magnéticas o tomografías, donde se requiere un aprendizaje profundo de características finas y jerárquicas.

## DenseNet
DenseNet conecta cada capa con todas las capas anteriores mediante conexiones densas, lo que mejora la propagación de características y el flujo de gradientes. En imágenes médicas, esto permite identificar detalles muy finos, como microlesiones o pequeños tumores, optimizando la precisión sin aumentar demasiado la complejidad de la red.

## Inception (GoogLeNet)
La arquitectura Inception combina convoluciones de diferentes tamaños dentro del mismo bloque, capturando simultáneamente características a distintas escalas. Esto es muy útil en imágenes médicas donde estructuras de distintos tamaños, como órganos y lesiones, deben ser detectadas en la misma imagen.

## U-Net
U-Net está diseñada para segmentación de imágenes y es ampliamente usada en medicina. Combina un camino de contracción (encoder) que captura contexto y un camino de expansión (decoder) que permite localizar estructuras con precisión. Es ideal para segmentar órganos, tumores o lesiones en radiografías, resonancias y tomografías.

## Arquitectura seleccionada
### ResNet ¿Por qué?
Permite redes profundas sin perder precisión: Las radiografías tienen detalles muy sutiles (pequeñas manchas, zonas opacas). Redes profundas como ResNet pueden capturar esas características, y sus conexiones residuales evitan que la información importante se “pierda” en capas muy profundas.

Alta efectividad comprobada en imágenes médicas: ResNet ha sido ampliamente usada en proyectos de diagnóstico médico, incluyendo radiografías de tórax, mostrando resultados confiables en clasificación de enfermedades como neumonía.

Equilibrio entre precisión y eficiencia: Comparada con VGG, ResNet necesita menos parámetros para lograr alta precisión, lo que significa menos consumo de memoria y menos tiempo de entrenamiento sin sacrificar exactitud.

Flexibilidad: Puedes usar versiones más pequeñas (ResNet-34) si los recursos son limitados, o más grandes (ResNet-50 o ResNet-101) si quieres máxima precisión.

En pocas palabras: ResNet captura patrones complejos de manera eficiente y estable, lo que es ideal para detectar anomalías sutiles en radiografías de tórax.



<img width="375" height="612" alt="image" src="https://github.com/user-attachments/assets/a392f990-76ad-4e59-a6bf-81f5e51d699d" />
