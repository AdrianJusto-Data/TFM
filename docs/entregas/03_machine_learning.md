# Entrega 03: Machine Learning

## 1. Qué problema resuelve el modelo
El producto (SmartScout) necesita identificar talento oculto. Para ello, el modelo resuelve un problema de **clasificación y recomendación**: asignar a un jugador joven (≤23 años) a uno de los **17 roles funcionales** (ej. `Pivote_Moderno`, `Extremo_Invertido`) basándose en su rendimiento estadístico, para que un ojeador con bajo presupuesto sepa qué tipo de jugador es y a quién se parece en el mercado.

## 2. Datos de entrada y salida
- **Entrada (X):** Las 12 features de percentiles por 90 minutos (`Gls90_pct`, `Ast90_pct`, `Int90_pct`, `TklW90_pct`, etc.). Excluimos las métricas de pase/posesión y `SCA/GCA` por el gap estructural de ScraperFC.
- **Salida (y):** La etiqueta `Primary_Position` (6 familias) o `TopRole1` (17 roles).
- **Riesgos controlados:** No hay *data leakage* porque usamos percentiles relativos a la liga/temporada para predecir el rol, y no variables post-procesamiento (como `Final_Score` o `Position_Rating`) que se calculan a partir de los propios roles.

## 3. Baseline y selección de modelos
Hemos diseñado y comparado tres enfoques:
1. **Baseline (Dummy Classifier):** Un modelo "tonto" que predice siempre la clase mayoritaria. Sirve para validar que el modelo real está aprendiendo de verdad.
2. **Modelo Supervisado (Random Forest):** Entrenado con un split 80/20 para predecir la familia posicional basándose en las 12 estadísticas. Demuestra la existencia de señal predictiva en las features.
3. **Modelo Principal (Similitud de Coseno - Fase 04):** Modelo no supervisado basado en instancias. Compara el vector del jugador contra los centroides de 3 jugadores "modelo" por cada uno de los 17 roles (KNN).

## 4. Validación y evaluación
- **Estrategia de separación:** Para el Random Forest, usamos un `train_test_split` estratificado (80% entrenamiento, 20% test). Para el motor de Coseno, usamos un Ground Truth de 51 estrellas mundiales, evaluando sobre una temporada específica (sin fuga de datos entre temporadas).
- **Resultados fuera de entrenamiento:**
  - *Baseline (Clase mayoritaria):* **21.56%** (solo acierta la clase más frecuente).
  - *Random Forest (Supervisado):* **88.89%** (Accuracy). Demuestra que las 12 features son altamente predictivas para la familia posicional.
  - *Similitud de Coseno (No Supervisado):* **70.6% Top-1** y **96.1% Top-3**.
- **Análisis de errores:** El Random Forest es muy bueno clasificando familias, pero el motor de Coseno es superior para el MVP porque permite *explicar* al usuario (ej. "se parece un 95% a Rodri"). Las limitaciones del motor de Coseno se dan al distinguir subtipos de la misma familia (ej. `Ariete` vs `Segundo_Delantero`), debido a la falta de datos de pase/posesión.

## 5. Decisión y uso en el producto
Seleccionamos la **Similitud de Coseno** como motor principal. Aunque el Random Forest es ligeramente más preciso clasificando familias, la Similitud de Coseno es **explicable** (no es una caja negra) y se alinea mejor con el flujo real de un ojeador: *"encuéntrame jugadores con un perfil similar a este"*.
La salida que consume el frontal Dash es el `TopRole1` del jugador, su `TopRole1_Score` (0-100), el `Position_Rating` y las recomendaciones generadas.