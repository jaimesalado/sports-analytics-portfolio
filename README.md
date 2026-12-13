# Sports Analytics Portfolio · Jaime Salado Muñoz

Portafolio de **Análisis de Datos e IA aplicada al deporte** (Fútbol, Scouting, Análisis Táctico y Rendimiento).

## Sobre mí

* **Data & BI Engineering:** Formado en SMR, ASIR y Máster FP en Inteligencia Artificial y Big Data. BI Engineering Associate en Accenture participando en proyectos para clientes como BBVA, AGBAR y GISS.
* **Fútbol desde dentro:** Experiencia en club desde encargo de material, delegado y segundo entrenador senior hasta dirigir cantera en el Conil C.F.
* **Especialización deportiva:** Máster en Big Data Deportivo y Máster en IA Aplicada al Deporte (Sports Data Campus) · IA aplicada al Análisis y Modelo de Juego (Athletic Club Football Center) · Scouting, Análisis Táctico y MBA en Football Management (AFEC & BeMagistral) · Licencia UEFA B.

## Proyectos y prácticas

| # | Proyecto | Stack / Entorno | Dataset / Contexto | Archivo |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Radiografía ofensiva y juego aéreo en LaLiga 24/25 | Databricks · Visualización | `laliga202425.csv` (1ª División, 2024-2025) | `laliga-24-25-databricks.pdf` |
| 2 | Análisis de Datos LaLiga 2024-2025 con PySpark en Databricks | PySpark · Spark SQL · Databricks | `laliga202425.csv` (617 jugadores · 83 columnas) | `practica-m2-pyspark-laliga-24-25.pdf` |
| 3 | Consultas SQL sobre Datos de Fútbol con MySQL (LaLiga 17/18) | SQL · MySQL | `mod3_football_data` (LaLiga SP1, 2017-2018 · 380 partidos) | `practica-m3t1-mysql-laliga-17-18.pdf` |
| 4 | Consultas sobre Datos de Fútbol con MongoDB (LaLiga 18/19) | NoSQL · MongoDB | `temporada1819` (LaLiga SP1, 2018-2019 · 380 documentos) | `practica-m3t2-mongodb-laliga-18-19.pdf` |
| 5 | Análisis de Eventos y Mapas de Goles en LaLiga (2020-2021) con Python | Python · pandas · matplotlib · seaborn | `eventos_2020_2021.csv` (LaLiga, 2020-2021) | `practica-m4t1-python-laliga-20-21.ipynb` |

### Detalle del nuevo proyecto (5 · Python · LaLiga 2020-2021)

* **Conteo de eventos y goles:** Recuento por `type_id` (356.832 eventos de tipo `1` y 936 goles con `type_id == 16`) y volumen de acciones por equipo entre los 20 clubes, encabezados por Barcelona (42.470) y Real Madrid (38.190).
* **Posiciones y evolución mensual:** Análisis de goles según `real_position` y evolución mensual de los goles del Real Madrid ordenados de septiembre a mayo.
* **Mapas de goles sobre el campo:** Función `pintar_campo` sobre coordenadas `(x, y)` para comparar goles con `x <= 83` de Benzema y Messi y localizar el gol desde `x >= 50` de menor coordenada `x`: Jorge de Frutos en `(52.8, 4.3)`.

## Estructura del repositorio

* `index.html`: Portafolio web interactivo con índice desplegable y visores de proyectos.
* `practica-m4t1-python-laliga-20-21.ipynb`: Notebook de Python con análisis de eventos y mapas de goles en LaLiga 2020-2021.
* `laliga-24-25-databricks.pdf`, `practica-m2-pyspark-laliga-24-25.pdf`, `practica-m3t1-mysql-laliga-17-18.pdf`, `practica-m3t2-mongodb-laliga-18-19.pdf`: Memorias e informes de prácticas anteriores.
* `foto-perfil.jpg`: Imagen de perfil del portafolio.
