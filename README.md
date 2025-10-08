# 🏋️‍♀️ Model Fitness — Análisis de Churn y Estrategia de Retención

## 📘 Descripción del Proyecto
**Model Fitness**, una cadena de gimnasios, busca reducir la pérdida de clientes mediante el uso de analítica de datos.  
El objetivo principal de este proyecto es **predecir la probabilidad de que un/a cliente cancele su membresía (churn)**, identificar perfiles de clientes según su comportamiento, analizar los factores más influyentes en la pérdida y **proponer estrategias efectivas de retención**.

El análisis se basa en datos de usuarios del mes previo y su estado de cancelación en el mes actual.  
📂 **Ruta del archivo:** `/datasets/gym_churn_us.csv`

---

## 🎯 Objetivos
1. Predecir la probabilidad de cancelación (churn) para el próximo mes.  
2. Identificar y describir grupos de clientes mediante técnicas de **clustering**.  
3. Analizar los factores que más influyen en la pérdida de usuarios.  
4. Elaborar **recomendaciones estratégicas** para mejorar la retención de clientes.

---

## 🧩 Descripción de los Datos

El dataset contiene dos tipos de información:

### **Datos del usuario (mes anterior)**
- `gender` — género del cliente  
- `Near_Location` — vive o trabaja cerca del gimnasio  
- `Partner` — trabaja en una empresa asociada  
- `Promo_friends` — se unió con una promoción “trae a un amigo”  
- `Phone` — proporcionó número telefónico  
- `Age` — edad  
- `Lifetime` — meses desde que se unió al gimnasio  

### **Datos de uso y membresía**
- `Contract_period` — duración del contrato (1, 3, 6 o 12 meses)  
- `Month_to_end_contract` — meses restantes hasta el fin del contrato  
- `Group_visits` — participa en sesiones grupales  
- `Avg_class_frequency_total` — frecuencia media de visitas por semana (histórica)  
- `Avg_class_frequency_current_month` — frecuencia media en el mes actual  
- `Avg_additional_charges_total` — gasto total en servicios adicionales (cafetería, productos, etc.)  
- `Churn` — etiqueta objetivo (1 = canceló / 0 = permaneció)

---

## ⚙️ Etapas del Proyecto

### **1. Análisis Exploratorio de Datos (EDA)**
- Revisión de la estructura del dataset (`.info()`, `.describe()`).
- Detección de valores ausentes y tipos de datos.
- Comparación de promedios entre clientes que se fueron y los que permanecen.
- Visualizaciones de distribuciones e histogramas.
- Matriz de correlación y mapa de calor.

### **2. Modelado Predictivo**
- Preparación de datos (codificación y escalado).
- División en conjuntos de entrenamiento y validación.
- Entrenamiento con dos modelos:
  - **Regresión Logística**
  - **Bosque Aleatorio (Random Forest)**
- Evaluación mediante **accuracy, precision, recall y F1-score**.
- Selección del modelo con mejor desempeño.

### **3. Segmentación (Clustering)**
- Estandarización de las características.
- Creación de dendrograma para estimar número de clústeres.
- Entrenamiento con **K-Means (n=5)**.
- Análisis de valores promedio y tasas de churn por clúster.
- Identificación de grupos con mayor riesgo de cancelación.

### **4. Conclusiones y Recomendaciones**
- Identificación de factores más relevantes en la retención.  
- Creación de **perfiles de cliente** según comportamiento y riesgo.  
- Propuestas estratégicas de marketing y fidelización.

---

## 📊 Resultados Esperados
- **Modelo predictivo** con buena capacidad de detección de clientes en riesgo.  
- **Perfiles de usuario** que faciliten campañas personalizadas.  
- **Acciones concretas** para reducir la tasa de cancelación.  
- **Recomendaciones estratégicas** para optimizar la atención y retención de clientes.

---

## 🧰 Herramientas Utilizadas
- **Python**  
- **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**  
- **Scikit-learn** (modelos de clasificación y clustering)  
- **SciPy** (dendrogramas jerárquicos)  
- **Jupyter Notebook**
