📊 Contexto del problema: El fraude con tarjetas es muy común y difícil de detectar porque ocurre en un mar de millones de transacciones diarias.

🧩 Características del dataset: Se incluyen variables como la distancia desde el hogar, si la compra fue en línea, si se usó chip o PIN, y la relación entre el precio de compra y el promedio habitual.

⚖️ Desbalance de clases: Hay muchísimas más transacciones legítimas que fraudulentas. Para equilibrar los datos se aplica la técnica SMOTE, que genera ejemplos sintéticos de la clase minoritaria.

🌲 Modelado con Random Forest: Se entrena un clasificador que identifica qué variables son más importantes. La más influyente resulta ser el ratio del precio de compra respecto al promedio, que distingue bien entre fraude y no fraude.

🧪 Pruebas y métricas: Se evalúan precisión, recall y matrices de confusión. Al incluir la variable de precio, el modelo parece “perfecto”, lo cual despierta sospechas de sobreajuste. Al quitarla, el rendimiento baja notablemente.

🔍 Experimentos adicionales: Se prueban técnicas como Isolation Forest y se analiza el impacto de falsos positivos (clientes legítimos bloqueados).

🛠️ Ingeniería de características: Se crean nuevas variables como “riesgo de viaje físico” para mejorar la detección, aunque no siempre aportan valor.

🚨 Producción: Finalmente se plantea cómo llevar el modelo a producción, ya sea en SQL con reglas if/else o mediante una API en Python. También se muestra cómo guardar y cargar el modelo entrenado.

En pocas palabras, mi proyecto combina teoría y práctica de machine learning aplicado a la detección de fraude financiero, mostrando tanto los retos (desbalance de datos, falsos positivos) como las soluciones (SMOTE, Random Forest, calibración de probabilidades, implementación en producción).