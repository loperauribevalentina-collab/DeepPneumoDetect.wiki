A continuación se presentan métricas de exactitud, precisión, especificidad y sensibilidad, acompañados de la matriz de confusión por cada conjunto:

# Resultados en entrenamiento
<img width="665" height="297" alt="image" src="https://github.com/user-attachments/assets/5f80ba83-84e5-4ea8-ab4e-2436e606372c" />
<img width="677" height="586" alt="image" src="https://github.com/user-attachments/assets/aa65188f-793a-47d5-8190-ce7858e2d2c8" />

# Resultados en prueba
<img width="657" height="292" alt="image" src="https://github.com/user-attachments/assets/f19b4234-1263-48bb-8df0-1152e0297aba" />
<img width="672" height="594" alt="image" src="https://github.com/user-attachments/assets/61220216-9bee-4355-b986-7275a01253bb" />

# Resultados en validación
<img width="649" height="275" alt="image" src="https://github.com/user-attachments/assets/11412c34-f16b-4712-af4c-9253fd9a24ca" />
<img width="673" height="586" alt="image" src="https://github.com/user-attachments/assets/41a93288-7faa-487f-815c-f86781a9178d" />

# Resultados generales
<img width="592" height="135" alt="image" src="https://github.com/user-attachments/assets/b86d8634-47d2-4546-82aa-0ab3d217a067" />
<img width="1054" height="707" alt="image" src="https://github.com/user-attachments/assets/02b8a436-2fec-493c-9435-e02e868135e0" />

## Conclusión
Los resultados nos permiten concluir que el modelo presenta un buen desempeño general, logrando reconocer correctamente una alta proporción de los casos. La diferencia entre los conjuntos indica una leve disminución en la capacidad de generalización, lo cual es esperable en modelos entrenados con datos reales y sugiere que el aprendizaje fue adecuado, aunque aún existe margen de mejora. El conjunto de validación sigue siendo muy pequeño e comparación  a los demás conjuntos, esto hace que los errores que cometa el modelo van a ser fuertemente penalizados al medir la exactitud. Se buscó hacer la implementación del modelo **conservando los conjuntos (train, test y val)** que nos proporcionaba la base de datos, sin volver a fusionarlos o generar data augmentation en validación o prueba para hacer la prueba final con **datos reales**, **NO modificados artificialmente**. 