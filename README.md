# 📊 Predicción de la Disposición a Pagar Más por Café de Colombia

Este proyecto busca predecir la **disposición de los consumidores a pagar un precio premium por café colombiano** mediante modelos de machine learning aplicados a datos de una encuesta de hábitos de consumo.

---

## 🚀 Resumen del Proyecto
- Se analizaron **1.000 registros** provenientes de una encuesta en Colombia.  
- Variables consideradas: edad, género, ingresos, frecuencia de consumo, tipo de café preferido y percepciones sobre calidad y marketing.  
- La variable objetivo fue **`DISPOSICION_A_PAGAR_MAS_POR_CAFE_DE_COLOMBIA`** (Sí/No).  
- Se aplicaron procesos de **limpieza, codificación y selección de variables** para mejorar la calidad de los datos.  

---

## 🛠️ Modelado y Resultados
- Algoritmos utilizados: **Regresión Logística, Árbol de Decisión, Random Forest, AdaBoost y XGBoost**.  
- Benchmark inicial con **LazyPredict** para comparar múltiples clasificadores.  
- **Mejores modelos**:  
  - **AdaBoostClassifier**  
  - **RandomForestClassifier**  
  - **XGBClassifier**  
- Todos estos superaron el **75% en accuracy, precision y recall**, alcanzando el criterio de éxito planteado.  

---

## 📈 Principales Hallazgos
- El **65% de los encuestados** está dispuesto a pagar más por café colombiano.  
- Factores influyentes: frecuencia de consumo, tipo de café preferido, percepción de calidad y factores de marketing.  
- Los **modelos basados en árboles** capturan mejor los patrones no lineales que los modelos lineales.  

---

## 📌 Conclusiones
- Es posible identificar perfiles de consumidores con alta probabilidad de pagar un precio premium.  
- Los resultados pueden apoyar **estrategias de marketing, segmentación y fijación de precios** para el café colombiano.  
- Se recomienda ampliar la base de datos e incluir variables numéricas continuas (ej. edad exacta, ingresos reales) y geográficas para mejorar la robustez del modelo.  

---

## 🧰 Tecnologías Utilizadas
- **Python**: pandas, scikit-learn, seaborn, xgboost  
- **LazyPredict** para benchmark de modelos  
- **Google Colab** y **Excel** para exploración y análisis  

---

## 👥 Autores
Proyecto desarrollado por **Grupo 7 - Bootcamp TalentoTech (Junio - Agosto 2025)**: Miguel Martinez.  