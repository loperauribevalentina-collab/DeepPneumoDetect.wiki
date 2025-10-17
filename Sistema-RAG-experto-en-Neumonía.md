# ¿Cómo se implementó en nuestro proyecto?
El sistema RAG (Retrieval-Augmented Generation) se implementa en el proyecto para mejorar la precisión y contextualización de las respuestas generadas por inteligencia artificial al trabajar con información sobre neumonía. En lugar de que el modelo de lenguaje genere respuestas solo con lo que sabe por entrenamiento, el RAG busca primero información relevante en una base de conocimiento (documentos médicos en PDF), la recupera mediante embeddings y luego la usa como contexto para que el modelo (LLM) redacte respuestas fundamentadas y actualizadas en español. Así, el sistema combina búsqueda semántica y generación de lenguaje natural, lo que permite obtener resultados más confiables, explicativos y adaptados a la evidencia científica que se le proporcionó al sistema.

# Modelos implementados
La siguiente tabla resume los resultados de modelos de embeddings y LLM utilizados:

<img width="1261" height="649" alt="image" src="https://github.com/user-attachments/assets/ee919ede-6284-437c-aed7-2a527ff098e4" />

## Selección de los mejores modelos
Según los resultados de la tabla comparativa, el modelo que mostró mejor desempeño global fue xlm-roberta-base-squad2, combinado con el modelo de embeddings BAAI/bge-m3. Este par logró una extracción de fragmentos más precisa y respuestas coherentes y contextualizadas con respecto a los demas modelos, evidenciando un bajo nivel de alucinación y una comprensión del contenido en español. Su respuesta fue más específica (“una infección adquirida en la comunidad”), lo que demuestra una mejor integración semántica entre el modelo de recuperación y el generador de respuestas.

En contraste, el modelo deepset/minilm-uncased-squad2 tuvo dificultades de coherencia y presentó respuestas más genéricas o incompletas, mientras que mrm8488/bert-spanish-squad2-es mejoró el rendimiento en idioma español, pero no alcanzó la precisión ni la profundidad del modelo multilingüe. Por tanto, se concluye que xlm-roberta-base-squad2 con BAAI/bge-m3 fue la combinación más robusta, precisa y con menor tendencia a generar información no sustentada (alucinación) dentro del sistema RAG.

### Recomendaciones para mejorar el desempeño del sistema RAG

Para mejorar los resultados, se recomienda ampliar la base de conocimiento, incorporar embeddings más específicos para el dominio biomédico en español y emplear modelos LLM más recientes e instructivos, como Flan-T5 o Llama-3, que mejoran la fluidez y la veracidad de las respuestas. Además, aplicar técnicas de re-ranking y verificación factual ayudaría a reducir errores y aumentar la confiabilidad del sistema RAG.

### #  Re-ranking:
Significa reordenar los resultados obtenidos. En un sistema RAG, cuando el modelo busca fragmentos de texto relevantes dentro de la base de datos, puede encontrar varios parecidos. El re-ranking usa otro modelo (más fino o especializado) para evaluar qué fragmentos son realmente los más útiles para responder la pregunta, y los coloca en mejor orden antes de pasarlos al LLM.
### # Verificación factual:
Consiste en comprobar que las respuestas sean verdaderas y basadas en hechos reales. Se hace comparando lo que dice el modelo con las fuentes originales o usando modelos que detectan inconsistencias.


