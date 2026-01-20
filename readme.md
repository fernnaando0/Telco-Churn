## 📡 Predicción de Fuga de Clientes (Telco Churn)
Este proyecto analiza datos de una empresa de telecomunicaciones para identificar qué clientes tienen probabilidad de abandonar el servicio (Churn). El objetivo es construir un modelo de Machine Learning capaz de detectar a estos clientes a tiempo para aplicar estrategias de retención.

# 🛠️ Tecnologías utilizadas
Python (Pandas, NumPy)

Visualización: Matplotlib, Seaborn

Machine Learning: Scikit-Learn (Decision Tree, Random Forest)

# 📊 Principales Hallazgos (EDA)
Durante el Análisis Exploratorio de Datos descubrimos patrones clave:

Ubicación: Ciudades como San Diego tienen una tasa de fuga alarmante (~65%).

Precio: Los clientes con facturas altas (>70$) son los más propensos a irse.

Contratos: Los contratos mensuales ("Month-to-month") son el mayor factor de riesgo.

Antigüedad: El riesgo se concentra en el primer año. Superados los 12-20 meses, la fidelidad se dispara.

# 🤖 Modelado y Resultados
Se probaron dos enfoques para resolver el problema del desbalanceo de clases (pocos clientes se van vs. muchos se quedan):

Árbol de Decisión (Baseline):

Accuracy: 79%

Recall (Detectar fugas): 23%

Random Forest (Class Weight Balanced):

Accuracy: 83%

Recall (Detectar fugas): 81% 

## Conclusión del Modelo
El modelo final (Random Forest) es capaz de anticipar el 81% de las fugas. Aunque esto genera algunos falsos positivos (precisión del 65%), priorizamos el Recall para asegurar que la empresa no pierda clientes valiosos por no detectarlos a tiempo.

# Variable más importante
El modelo determinó que Tenure (Antigüedad) es el predictor número uno. Esto sugiere que la estrategia de negocio debe centrarse agresivamente en la retención durante los primeros 12 meses de vida del cliente.