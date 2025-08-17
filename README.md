# 📊 Churn Prediction - Telecom Dataset  

Este proyecto corresponde al **Desafío Telecom X parte 2**, cuyo objetivo es predecir la **cancelación de clientes (churn)** en una empresa de telecomunicaciones a partir de información contractual, de facturación y de servicios contratados.  

---

## 📌 Objetivos del Proyecto  
- Construir modelos de machine learning que predigan si un cliente cancelará su contrato.  
- Analizar la importancia de las variables que influyen en la cancelación.  
- Comparar el rendimiento de distintos modelos.  
- Proponer estrategias de retención basadas en los resultados.  

---

## 📂 Archivos del Proyecto  
- **`TelecomX_Data_2.json`** → Archivo de datos con información de clientes, contratos y facturación.  
- **`Telecom_X_Parte_2.ipynb`** → Notebook principal con el análisis exploratorio, la preparación de datos, la creación de modelos y la interpretación de resultados.  

---

## ⚙️ Modelos Evaluados  
Se entrenaron y compararon los siguientes modelos:  
- **Regresión Logística**  
- **K-Nearest Neighbors (KNN)**  
- **Random Forest**  
- **Support Vector Machine (SVM)**  
- **XGBoost**  

---

## 📈 Resultados Principales  
- **Regresión Logística** obtuvo el mejor balance con un **accuracy de 80%** y **recall de 54%** en la clase churn.  
- **Random Forest** y **XGBoost** mostraron buen rendimiento, aunque con un ligero sobreajuste.  
- **Factores críticos en la cancelación**:  
  - Contratos mensuales  
  - Baja antigüedad (tenure)  
  - Pagos con *Electronic Check*  
  - Cargos mensuales elevados  
  - Falta de servicios de soporte técnico y seguridad online  

---

## 🛠️ Tecnologías Utilizadas  
- Python 3.11.13  
- Pandas, Numpy, Scikit-learn  
- Matplotlib, Seaborn  
- XGBoost  
