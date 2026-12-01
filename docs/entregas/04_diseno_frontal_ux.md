# Entrega 04: Diseño del Frontal y UX

## 1. Utilidad y valor del producto
**Usuario objetivo:** Ojeadores y analistas de clubes con presupuestos limitados (canteras, divisiones de plata) que necesitan encontrar talento oculto de forma objetiva.
**Problema:** El scouting tradicional es caro, lento y está lleno de sesgos personales.
**Valor:** SmartScout democratiza el acceso a datos avanzados. El MVP permite descubrir jugadores jóvenes (≤23 años) con un rendimiento estadístico similar al de estrellas consolidadas. El usuario podrá decidir **qué jugador fichar** basándose en un `Final_Score`, filtrar por atributos y ver a qué estrella se parece.

## 2. Flujo de usuario
1. **Descubrimiento (Explorador):** El ojeador entra y filtra los 21.000 jugadores por edad (<23), minutos jugados y familia posicional (ej. `MF_Ofensivo`).
2. **Análisis individual (Ficha):** Hace clic en un jugador y visualiza su radar de percentiles, su valor de mercado y su rol.
3. **Búsqueda de alternativas (Similitud):** Si busca un "nuevo Rodri", usa el buscador de similitud KNN para obtener un ranking de candidatos baratos.
4. **Toma de decisión (Comparador):** Finalmente, pone al jugador objetivo frente a frente con el jugador de su plantilla actual (1v1) para justificar la decisión ante el director deportivo.

## 3. Diseño del frontal
La aplicación está implementada usando **Plotly Dash**, priorizando una estética limpia, profesional y con un código de colores consistente para toda la plataforma (azul corporativo, blanco y grises para máxima legibilidad).

![Pantalla de Comparador](/docs/imagenes/dash_inicio.png)
*Fig 1. Dashboard principal con KPIs del modelo (Top-3 96.1%) y navegación.*

![Pantalla de Comparador](/docs/imagenes/dash_ficha.png)
*Fig 2. Ficha del jugador con radar de percentiles, valor de mercado, Top-3 roles y similares.*

![Pantalla de Comparador](/docs/imagenes/dash_comparador1.png)
![Pantalla de Comparador](/docs/imagenes/dash_comparador2.png)
*Fig 3. Comparador 1v1 con radares superpuestos, barras de ventaja y tabla detallada.*

## 4. Experiencia de usuario (UX)
- **Claridad de la información:** Hemos huido de los números brutos que confunden (ej. `28.667063...`). Usamos percentiles (0-100) agrupados en un código de colores semáforo (Verde = Top 10%, Rojo = Bottom 5%).
- **Gestión de métricas inversas:** En el comparador y la ficha, métricas como "Tarjetas Amarillas" o "Faltas" se marcan con una flecha hacia abajo (`↓`) y una nota explicativa, evitando que el usuario malinterprete que "más faltas" es mejor.
- **Controles:** Uso de sliders (edad, minutos) y dropdowns con buscador (jugadores) para que los filtros se apliquen de forma reactiva y fluida.
- **Gestión de resultados inciertos:** Cuando los filtros del explorador devuelven 0 jugadores, la interfaz no se rompe; muestra un mensaje amigable indicando el estado vacío.

## 5. Continuidad hacia el MVP final
- **Partes implementadas:** Las 7 pestañas de Dash (Inicio, Explorador, Ficha, Comparador, Similitud, Cross-section y Metodología) estarán totalmente funcionales para la presentación.
- **Conexión con los datos/modelos:** La app Dash no recalcula el modelo pesado. Se conecta directamente a los artefactos Gold (`data/gold/scouting_dataset_FINAL.parquet` y `top_promesas.csv`) y usa el módulo `app_dash/utils/similitud.py`. Esto asegura que los tiempos de carga sean de milisegundos.
- **Mejoras futuras:** A medio plazo, integraremos el scraping en vivo para actualizar los Parquet y añadiremos un modelo de regresión para predecir el precio futuro del jugador.