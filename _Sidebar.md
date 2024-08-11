En este estudio, se utilizó el conjunto de datos "Formula1_2023season_raceResults.csv", disponible en el repositorio de GitHub "formula1-datasets" de toUpperCase78. Este conjunto de datos contiene información detallada sobre los resultados de todas las carreras de la temporada 2023 de Fórmula 1, incluyendo la posición final, el piloto, el equipo, la posición de salida, los tiempos de vuelta rápida y otras métricas relevantes.

Procedimientos Adoptados
Para el análisis, se empleó el entorno de trabajo RStudio, un entorno de desarrollo integrado (IDE) para el lenguaje de programación R [2], ampliamente utilizado en la comunidad científica y estadística por su versatilidad y capacidades en el manejo y análisis de datos.

El objetivo principal del estudio fue desarrollar un modelo de regresión lineal capaz de predecir la posición final de un piloto o equipo en una carrera de Fórmula 1 utilizando las variables independientes disponibles en el conjunto de datos. La variable dependiente seleccionada fue "Position" (Posición final del piloto), y las variables implementadas fueron:
Variables independientes:
•	No (Número del piloto)
•	Driver (Nombre del piloto)
•	Team (Equipo al que pertenece el piloto)
•	Starting Grid (Posición de salida en la parrilla)
•	Laps (Número de vueltas completadas)
•	Fastest Lap Time (Tiempo de vuelta rápida del piloto)

![image](https://github.com/user-attachments/assets/c49b2d3c-a70a-41f1-a346-fa62d9cc8f5b)

	![image](https://github.com/user-attachments/assets/fa9497a5-e52a-4b2a-8582-066181959d33)

Preprocesamiento de Datos
Antes de ajustar el modelo, se realizó un preprocesamiento de los datos que incluyó:
	Eliminación de variables no relevantes.
Codificación de variables categóricas como "Team" y "Driver" utilizando codificación de variables dummy.
Imputación de valores faltantes con la media de cada columna.
Identificación y tratamiento de valores problemáticos en la variable "Position".
Conversión de la variable "Position" a formato numérico.
División del conjunto de datos en dos subconjuntos: un conjunto de entrenamiento (80% de los datos) y un conjunto de prueba (20% de los datos restantes).
	Ajuste del Modelo
El modelo de regresión lineal se ajustó utilizando el conjunto de entrenamiento, con "Position" como variable dependiente y las demás variables como independientes. Se utilizó la función lm para el ajuste inicial del modelo, y se aplicó el método StepAIC del paquete MASS para la selección de variables y refinamiento del modelo.
	Validación y Evaluación
Se evaluó el rendimiento del modelo en el conjunto de prueba mediante las siguientes métricas:
Error cuadrático medio (RMSE)
![image](https://github.com/user-attachments/assets/1fed5793-46ad-4083-ab44-6436bdf10932)

Coeficiente de determinación (R²)
![image](https://github.com/user-attachments/assets/69f9873b-be3c-424f-bcdc-e9d5a008320d)

	Análisis de residuos
Además, se verificó la multicolinealidad mediante el cálculo del VIF (Factor de Inflación de Varianza) utilizando el paquete car.
	Técnicas de Regularización
Para mejorar la robustez del modelo, se implementaron técnicas de regularización Ridge y Lasso utilizando el paquete glmnet [3]. Estos métodos fueron validados mediante validación cruzada para identificar el valor óptimo de lambda, asegurando así la minimización del error de predicción y la selección adecuada de variables.

Predicciones
El modelo ajustado se utilizó para realizar predicciones de la posición final de pilotos y equipos en futuras carreras, proporcionando los valores de las variables independientes correspondientes. Se estableció un nivel de significancia estadística de p < 0.05 para determinar la importancia de las variables independientes en la predicción de la posición final.

Este estudio se basó únicamente en el análisis de un conjunto de datos públicos y no confidenciales
