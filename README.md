# Sports Analytics Portfolio · Jaime Salado Muñoz

Portafolio de **Análisis de Datos e IA aplicada al deporte** (Fútbol, Scouting, Análisis Táctico y Rendimiento).

## Sobre mí

- **Data & BI Engineering:** Formado en SMR, ASIR y Máster FP en Inteligencia Artificial y Big Data. BI Engineering Associate en Accenture participando en proyectos para clientes como BBVA, AGBAR y GISS.
- **Fútbol desde dentro:** Experiencia en club desde encargo de material, delegado y segundo entrenador senior hasta dirigir cantera en el Conil C.F.
- **Especialización deportiva:** Máster en Big Data Deportivo y Máster en IA Aplicada al Deporte (Sports Data Campus) · IA aplicada al Análisis y Modelo de Juego (Athletic Club Football Center) · Scouting, Análisis Táctico y MBA en Football Management (AFEC & BeMagistral) · Licencia UEFA B.

## Proyectos y prácticas

| # | Proyecto | Stack / Entorno | Dataset / Contexto | Archivo(s) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Radiografía ofensiva y juego aéreo en LaLiga 24/25 | Databricks · Visualización | `laliga202425.csv` (1ª División, 2024-2025) | `laliga-24-25-databricks.pdf` |
| 2 | Análisis de Datos LaLiga 2024-2025 con PySpark en Databricks | PySpark · Spark SQL · Databricks | `laliga202425.csv` (617 jugadores · 83 columnas) | `practica-m2-pyspark-laliga-24-25.pdf` |
| 3 | Consultas SQL sobre Datos de Fútbol con MySQL (LaLiga 17/18) | SQL · MySQL | `mod3_football_data` (LaLiga SP1, 2017-2018 · 380 partidos) | `practica-m3t1-mysql-laliga-17-18.pdf` |
| 4 | Consultas sobre Datos de Fútbol con MongoDB (LaLiga 18/19) | NoSQL · MongoDB | `temporada1819` (LaLiga SP1, 2018-2019 · 380 documentos) | `practica-m3t2-mongodb-laliga-18-19.pdf` |
| 5 | Análisis de Eventos y Mapas de Goles en LaLiga (2020-2021) con Python | Python · pandas · matplotlib · seaborn | `eventos_2020_2021.csv` (LaLiga, 2020-2021) | `practica-m4t1-python-laliga-20-21.ipynb` / `.pdf` |
| 6 | Análisis Táctico Final Champions League 2013-2014 (Real Madrid 4-1 Atlético) | Python · StatsBomb · mplsoccer | StatsBomb Open Data · Final UCL 2013-2014 (Lisboa) | `final-champions-2013-2014-python.pdf` |
| 7 | Red de Pases del FC Barcelona en la Final de Champions League 2009 | Python · StatsBomb · mplsoccer | StatsBomb Open Data · Final UCL 2009 (FC Barcelona) | `red_pases_barcelona_ucl_2009.ipynb` / `.pdf` |
| 8 | Análisis de Scouting Málaga CF vs Real Betis (LaLiga 2015/2016 · 10 Jornadas) | Python · Power Query · Power BI · StatsBomb | StatsBomb Open Data · LaLiga 2015-2016 (10 partidos) | `Informe_Tactico_Malaga_Betis_LaLiga 2015-2016.pdf` |

### Detalle de los proyectos más recientes

- **5 · Python · LaLiga 2020-2021:** Recuento por `type_id` (356.832 eventos de tipo `1` y 936 goles con `type_id == 16`), volumen de eventos por equipo (encabezados por Barcelona con 42.470 y Real Madrid con 38.190), goles por `real_position`, evolución mensual de goles del Real Madrid (septiembre a mayo) y mapas en el campo con `pintar_campo` (Benzema y Messi con `x <= 83` y gol desde `x >= 50` de menor `x`: Jorge de Frutos en `(52.8, 4.3)`).
- **6 · Python · Final Champions League 2013-2014:** Análisis táctico sobre *event data* abierto de StatsBomb (JSON) con `pandas`, `numpy`, `matplotlib`, `seaborn` y `mplsoccer`, incluyendo mapas y barras de tiros de Real Madrid (4 goles, 4 tiros a portería, 11 fallados) y Atlético de Madrid (1 gol, 4 salvados, 8 fallados), redes de pases y mapas zonales de recuperaciones de balón.
- **7 · Python · Final Champions League 2009:** Construcción y visualización de la red de pases completados (*pass network*) del FC Barcelona en la final de 2009 con `pandas`, `numpy`, `matplotlib` y `mplsoccer`, calculando posiciones medias de los jugadores, volumen de pases por nodo y conexiones entre parejas sobre el campo.
- **8 · Python & Power BI · Málaga CF vs Real Betis (2015/2016):** Informe táctico tras 10 jornadas sobre StatsBomb Open Data con extracción en Python, transformación en Power Query y dashboard interactivo en Power BI: Real Betis con 12 puntos (40,0 %), 10 goles a favor y 16 recibidos, Rubén Castro con 6 goles frente a 2,73 xG, pérdidas en iniciación del Betis (Westermann 9, Vargas 8, Bruno 7, Piccini 6) y pérdidas propias del Málaga en laterales (Rosales 14, Boka 10, Angeleri 8, Weligton 7) para definir el plan de partido[cite: 42, 44, 45, 48, 50, 51, 52].

## Estructura del repositorio

- `index.html`: Portafolio web interactivo con índice desplegable y visores de proyectos.
- `Informe_Tactico_Malaga_Betis_LaLiga 2015-2016.pdf`: Informe táctico de scouting Málaga CF vs Real Betis (LaLiga 2015/2016)[cite: 42].
- `red_pases_barcelona_ucl_2009.ipynb` y `red_pases_barcelona_ucl_2009.pdf`: Notebook y memoria/informe de la red de pases del FC Barcelona en la Final de Champions League 2009.
- `final-champions-2013-2014-python.pdf`: Análisis táctico y visualizaciones de la Final de Champions League 2013-2014.
- `practica-m4t1-python-laliga-20-21.ipynb` y `practica-m4t1-python-laliga-20-21.pdf`: Notebook y memoria de análisis de eventos y mapas de goles en LaLiga 2020-2021.
- `laliga-24-25-databricks.pdf`, `practica-m2-pyspark-laliga-24-25.pdf`, `practica-m3t1-mysql-laliga-17-18.pdf`, `practica-m3t2-mongodb-laliga-18-19.pdf`: Memorias e informes de prácticas anteriores.
- `foto-perfil.jpg`: Imagen de perfil del portafolio.
