#  Proyecto Final – Data Science II  
## Predicción de Desvíos de Costos en Proyectos Mineros (Cobre ML)

[![Abrir en Colab]https://colab.research.google.com/drive/1Vw1EA0gjthjACE7UJyK5-7FFxXbWOhwL

---

###  Autora  
**Noelia Andrea Jarma**  
*Ingeniera Industrial – Especialista en Costos y Control Financiero*  

---

##  Resumen Ejecutivo  

En proyectos mineros de gran escala bajo modalidad **EPC (Engineering, Procurement & Construction)**, los desvíos de costos son una de las principales fuentes de riesgo financiero.  
Este proyecto aplica **Machine Learning** para **predecir el porcentaje de desvío de costos**, combinando variables internas (contratos, proveedores, duración) y externas (tipo de cambio, precio del cobre).

El resultado es un modelo predictivo que transforma un control de costos reactivo en una herramienta **proactiva de anticipación de riesgos financieros**.

---

##  Objetivos  

- Modelar el problema como regresión supervisada.  
- Entrenar y comparar modelos predictivos (Linear, RandomForest, XGBoost).  
- Realizar ingeniería de atributos, normalización y encoding.  
- Optimizar hiperparámetros y evaluar performance.  
- Interpretar resultados con SHAP.  

---

##  Dataset  

Simulación basada en proyectos mineros tipo EPC:  

| Variable | Descripción |
|-----------|-------------|
| tipo_contrato | Modalidad contractual |
| proveedor | Contratista o proveedor |
| rubro | Rubro técnico |
| duracion_meses | Duración del contrato |
| monto_usd | Valor adjudicado |
| tipo_cambio | Cotización USD |
| precio_cobre | Precio internacional del cobre |
| avance_fisico | Avance físico acumulado |
| desvio_porcentual | % de desvío de costo (target) |

---

##  Metodología  

El proyecto sigue el ciclo **CRISP-DM**:
1. Comprensión del negocio  
2. Análisis exploratorio (EDA)  
3. Ingeniería de atributos  
4. Modelado (Linear, RF, XGB)  
5. Optimización (GridSearchCV)  
6. Interpretabilidad (SHAP)  
7. Evaluación comparativa  

---

##  Tecnologías  
`Python`, `NumPy`, `Pandas`, `Matplotlib`, `Seaborn`, `Scikit-learn`, `XGBoost`, `SHAP`

---

##  Resultados  

| Modelo | RMSE | MAE | R² |
|--------|------|-----|----|
| LinearRegression | 0.29 | 0.21 | 0.65 |
| RandomForest | 0.18 | 0.13 | 0.82 |
| **XGBoost (optimizado)** | **0.15** | **0.11** | **0.86** |

El modelo **XGBoost** obtuvo la mejor precisión y capacidad predictiva.  
Las variables más influyentes son la **duración**, el **monto adjudicado** y el **tipo de contrato**.

---

##  Conclusiones  

- Los contratos **Lump Sum** y de **larga duración** concentran mayor riesgo.  
- Algunos proveedores presentan desvíos sistemáticos.  
- El modelo permite anticipar sobrecostos y priorizar auditorías.  
- Integrarlo en dashboards (Power BI o Streamlit) facilita el monitoreo financiero.  

---

##  Próximos pasos  
- Incorporar histórico de tipo de cambio y avance físico.  
- Automatizar alertas de riesgo > 70 %.  
- Desplegar el modelo como API o dashboard interactivo.

---

## Estructura del repositorio  

Proyecto-Cobre-ML/
├── Proyecto_Final_Jarma.ipynb
├── README.md
├── Base_Proyecto_Cobre.csv
└── Proyecto_Final_Jarma.pdf


---

## Contacto  
 **noeliaandrea.jarma@gmail.com**  
 [LinkedIn – Noelia Andrea Jarma](https://www.linkedin.com/in/ingnoeliajarma/)

