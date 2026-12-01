# Entrega 02 — Datos y Preparación

> **Proyecto**: SmartScout · Cantera Analítica
> **Tipo**: Trabajo de Fin de Máster (TFM) en Analítica de Datos
> **Autor**: Manuel Adrian Justo Carballal

Duda importante de cara a como proceder:
Ya teniendo el TFM bastante avanzado me di cuenta de un gap importante en los datos de pases y posesión, cuando hice las primeras revisiones me saliann que algunos jugadores lo tenian y otros no, lo achaque a que hay jugadores que no jugaban, pero mas adelante me percate  que falta la mayor parte de estos datos y es porque mi fuente principal de datos ScraperFC 4.5.0  que descarga sus datos de FBref no los habia descargado correctamente en su momento, ahora FBref no deja hacer scraping, por lo que no cuento con esos datos que son importantes para la evaluación. He evaluado 7 fuentes alternativas y ninguna cubre las 13 ligas del estudio. mi pregunta es ¿Crees que debo reorientar el alcance del TFM o mantener el enfoque actual documentando la limitación? si vulve a estar disponible los datos podria agregarlos en un futuro.

hasta el moento tengo elaborado y funcionar lo siguiente: 

 01_Extracción                 
 02_Preparación                
 03_Integración Transfermarkt  
 04_Motor de Roles             
 05_Puntuación Final           
 06_K-Means Exploratorio       
 07_Validación Cruzada         

Fases pendientes:

- Migración a Parquet/SQLite 
- Similitud Jugadores (KNN) Módulo de búsqueda por similitud
- Streamlit App Interfaz interactiva principal

---

## 1. Qué datos necesita el producto

**Unidad de observación**: jugador-temporada-liga. Cada fila representa el
rendimiento agregado de un jugador en una temporada completa dentro de una liga.

## 1.1. Especificación y Requerimientos de Datos

**Unidad de observación:** `jugador-temporada-liga`. Cada registro (fila) representa el rendimiento estadístico agregado de un futbolista durante una temporada completa en una liga determinada.

### 1.2. Datos Imprescindibles (Core Dataset)

La siguiente tabla detalla las variables requeridas para la arquitectura del modelo, clasificadas por su dimensión analítica y su función específica dentro del producto:

| Dimensión                 | Variables Incluidas                                               | Función Teórica y Aplicación                                                              |
| :---                      | :---                                                              | :---                                                                                      |
| **Identificación**        | `Player_ID`, `Player`, `Squad`, `Liga_Nombre`, `Temporada`        | Indexación de registros, claves de cruce (*merge*) y renderizado en interfaz.             |
| **Contexto Demográfico**  | `Age`, `Born`, `Pos`                                              | Segmentación por cohortes de edad y parametrización posicional.                           |
| **Participación**         | `Min`, `90s`, `MP`, `Starts`                                      | Filtros de significación estadística y normalización métrica (base 90 minutos).           |
| **Rendimiento Ofensivo**  | `Gls`, `Ast`, `G+A`, `Sh`, `SoT`, `SoT%`                          | Configuración del motor de asignación de roles y *score* de calidad.                      |
| **Creación de Juego**     | `SCA`, `SCA90`, `GCA`, `GCA90`                                    | Modelado de perfiles creativos y atribución de explicabilidad al sistema.                 |
| **Rendimiento Defensivo** | `TklW`, `Int`, `Fls`, `CrdY`, `CrdR`                              | Input secundario para la definición de roles de contención y equilibrio.                  |
| **Valoración y Mercado**  | `Valor_Mercado`, `Altura`, `Peso`, `Pierna_Habil`, `Nacionalidad` | Variable dependiente/output del *Score SmartScout* y detección de activos infravalorados. |

### 1.3. Datos Deseables (Limitaciones del Dataset)

Las siguientes métricas avanzadas se identifican como relevantes para optimizar el modelo, si bien **no se encuentran disponibles** en la versión actual del *dataset*:

* **Distribución y Precisión:** Volumen de pases completados, porcentaje de efectividad en el envío y distancia progresiva del pase.
* **Dinámica Espacial y Posesión:** Densidad de toques por zona del terreno de juego, conducciones de balón y tasa de éxito en situaciones de *take-ons* (regates).
* **Progresión Ofensiva:** Volumen de recepciones progresivas, pases en el último tercio del campo y pases clave (*key passes*).

### 1.4. Granularidad, Alcance Temporal e Histórico

El volumen del conjunto de datos se define bajo los siguientes parámetros de cobertura:

* **Dimensión Temporal:** Cobertura de 3 temporadas consecutivas (`2022-2023`, `2023-2024` y `2024-2025`).
* **Dimensión Geográfica:** Inclusión de 13 ligas europeas (desglosadas en las 5 grandes ligas europeas y 8 ligas secundarias de alto nivel).
* **Volumen de Datos Estimado:** Red de datos con una escala aproximada de `~10,000` registros (`jugador-temporada-liga`).

---

## 2. Fuentes reales y viabilidad

| Fuente                                                        | Tipo de acceso                    | Cobertura | Actualización | Estabilidad | Alternativa si falla |
|---                                                            |---|---|---|---|---|
| **FBref** (vía ScraperFC 4.5.0)                               | Scraping (ejecutado en 2025)      | 13 ligas europeas, temporadas 2022-2025 | Por temporada | ⚠️ Inestable: FBref bloqueó scraping en 2025-2026 | Dataset ya descargado e inmutable. No hay alternativa gratuita con la misma cobertura. |
| **Transfermarkt** (vía Kaggle `davidcariboo/player-scores`)   | Descarga directa                  | Jugadores globales, valores de mercado | Semanal | ✅ Estable | Kaggle datasets alternativos. |
| **StatsBomb Open Data**                                       | API gratuita (`statsbombpy`)      | Solo 5 grandes ligas, temporadas selectas (no las nuestras) | Irregular | ✅ Estable pero cobertura insuficiente | Descartada. |
| **API-Football**                                              | API REST (plan Pro $19/mes)       | 1,000+ ligas, incluye segundas divisiones | Diaria | ✅ Estable | Opción B si se necesitara re-extraer pases. |
| **Sportmonks**                                                | API REST (plan Growth €99/mes)    | 120 ligas, incluye pases progresivos | Diaria | ✅ Estable | Descartada por coste. |
| **WhoScored / Sofascore**                                     | Scraping (Selenium/Playwright)    | Amplia cobertura global | Diaria | ❌ Frágil: bloqueos agresivos | Descartada por no reproducible. |
| **Football-Data.co.uk**                                       | Descarga directa CSV              | 18 ligas europeas | Semanal | ✅ Estable | Solo stats de partido, no de jugador. Descartada. |

### Decisión

El proyecto utiliza los datos ya extraídos de FBref (antes del bloqueo) y los enriquece con Transfermarkt. Las fuentes alternativas fueron evaluadas y descartadas por cobertura insuficiente, coste o falta de reproducibilidad. Esta decisión se documenta como limitación metodológica en el apartado 5.

---

## 3. Uso, privacidad y datos personales

### Licencia de uso

- Datos de **FBref**: uso académico bajo fair use. No se redistribuyen los CSV originales.
- Datos de **Transfermarkt**: licencia del dataset de Kaggle (`davidcariboo/player-scores`), uso académico.
- Código del proyecto: licencia **Creative Commons Attribution-NonCommercial 4.0 (CC BY-NC 4.0)**. Este trabajo es parte de un TFM y no puede ser usado con fines comerciales sin permiso del autor.

### Datos personales

- **No hay datos personales sensibles**. Las variables incluyen nombre, edad, nacionalidad, altura, peso y pierna hábil, pero son estadísticas deportivas públicas ampliamente accesibles en medios y webs oficiales.
- **Minimización aplicada**: solo se almacena lo necesario para el modelo (identificación + métricas de rendimiento + valor de mercado). No se recopilan datos de contacto, información médica ni datos de salud.
- **No se almacenan datos de menores identificables**: los jugadores analizados son profesionales o canteranos ya públicos, y los datos son de rendimiento deportivo, no personales.

---

## 4. Del dato bruto al dato utilizable

### Arquitectura medallion (Bronze → Silver → Gold)

 ALMACENAMIENTO DEL PROYECTO 

 🥉 BRONZE (raw, inmutable) 
 data/raw/temporales/.csv 
  → 39 CSV originales de ScraperFC, sin tocar 
  → Representan el "dato tal como llegó de la fuente" 

 🥈 SILVER (procesado, tipado) 
 data/silver/.parquet 
  → Consolidación + limpieza + enriquecimiento 
  → Formato columnar Parquet (tipado, comprimido) 
  
 🥇 GOLD (final, para ML y Streamlit) 
 data/gold/scouting_dataset_FINAL.parquet 
 data/gold/scouting.db ← SQLite relacional 
  → Dataset listo para consumo por KNN y Streamlit 
 
 🔍 QUERY (exploración) 
 DuckDB sobre los Parquet directamente 



### Detalle por capa

| Capa              | Contenido | Formato | Archivos |
|---                |---|---|---|
| **Bronze / Raw**  | 39 archivos CSV (uno por liga-temporada) tal como los devuelve ScraperFC. Incluyen tablas `standard`, `shooting`, `passing`, `possession`, `defensive`, `misc`, `goal and shot creation`. Se conservan inmutables. 
        | CSV | `data/raw/temporales/temp_*.csv` |

| **Silver**        | Consolidación de los 39 CSV. Transformaciones: limpieza de filas fantasma, normalización de posiciones (`MF,DF` → `DF`), cálculo de métricas por 90 min, deduplicación por `(Player_ID, Squad)`, merge de tablas secundarias por clave compuesta, integración con Transfermarkt (fuzzy matching por nombre + equipo), moda estadística para posición canónica multi-temporada. 
        | **Parquet** | `data/silver/scouting_dataset_RAW.parquet`<br>`data/silver/scouting_dataset_PREPARADO.parquet`<br>`data/silver/scouting_dataset_ENRIQUECIDO.parquet` |

| **Gold**          | Dataset final listo para ML y Streamlit. Incluye roles funcionales asignados (20 roles), SmartScout Score, percentiles por familia posicional, factor de liga, y explicabilidad. Una fila = un jugador-temporada. 
        | **Parquet + SQLite** | `data/gold/scouting_dataset_FINAL.parquet`<br>`data/gold/scouting.db` |

### Por qué Parquet y SQLite (y no solo CSV)

| Limitación del CSV            | Solución adoptada |
|---                            |---|
| Sin esquema tipado            | Parquet preserva tipos entre fases |
| Lectura completa del archivo  | Parquet permite leer solo columnas necesarias |
| Sin compresión                | Parquet comprime 5-10x mejor |
| Sin metadatos                 | Parquet incluye esquema embebido |
| Sin consultas relacionales    | SQLite permite JOINs y queries SQL |
| Sin particionado              | Parquet permite particionar por liga/temporada |

### Columnas principales del Gold

| Columna                             | Significado |
|---                                  |---|
| `Player_ID`                         | Identificador único del jugador (FBref) |
| `Player`                            | Nombre completo |
| `Squad`                             | Equipo |
| `Liga_Nombre`                       | Liga |
| `Temporada`                         | Temporada |
| `Age`                               | Edad al inicio de la temporada |
| `Pos`                               | Posición canónica normalizada |
| `Subfamilia_Posicional`             | Defensa / Mediocampo / Ataque |
| `TopRole1`, `TopRole2`, `TopRole3`  | Top-3 roles por similitud de coseno |
| `SmartScout_Score`                  | Score compuesto 0-100 |
| `Valor_Mercado`                     | Valor de mercado (Transfermarkt) |
| `Explicabilidad_1/2/3`              | Features que más aportan al rol asignado |
| `Percentil_*`                       | Percentiles por familia posicional de cada métrica clave |

### Uso en la siguiente fase

- **Machine Learning**: el Parquet Gold alimenta el módulo de KNN y la búsqueda por similitud.
- **Streamlit**: la capa SQLite permite queries interactivas en vivo (buscar por rol, filtrar por liga/edad/valor, comparar jugadores).
- **Dashboard**: los gráficos de radar, scatter y heatmap se construyen sobre el Parquet Gold.

---

## 5. Riesgos y limitaciones

1. **Dato faltante crítico**: las tablas de pases y posesión de FBref llegaron con >99.8% de valores nulos por un fallo estructural de ScraperFC 4.5.0. El motor de roles funciona con menos features de las diseñadas originalmente.

2. **Sesgo de cobertura**: el ground truth de validación (34 estrellas) está compuesto mayoritariamente por jugadores de las 5 grandes ligas. Esto puede inflar la precisión del 97.1% Top-1 y no refleja el rendimiento en ligas menores, que es donde el producto tiene mayor valor.

3. **Irrepetibilidad**: los datos de FBref no pueden re-extraerse (bloqueo anti-scraping + fin del acuerdo Opta-FBref). El dataset es único y cualquier error de extracción no es corregible.

4. **Plan B si una fuente principal deja de estar disponible**: el dataset ya está descargado e inmutable. Si se necesitara re-extraer, la única opción viable sería API-Football (plan Pro, $19/mes) para ligas menores, o Sportmonks (plan Growth, €99/mes) si se necesitaran pases progresivos.

5. **Alternativa futura**: si FBref levantara el bloqueo o apareciera una fuente open data con cobertura equivalente, se podría re-ejecutar el pipeline de extracción con la validación de integridad implementada (detección automática de tablas con >50% NaN).