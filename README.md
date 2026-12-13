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
| 7 | Red de Pases del FC Barcelona en la Final de Champions League 2009 | Python · StatsBomb · mplsoccer | StatsBomb Open Data · Final UCL 2009 (FC Barcelona) | `analisis_pases_barcelona_final_ucl_2009.ipynb` / `.pdf` |
| 8 | Análisis de Scouting Málaga CF vs Real Betis (LaLiga 2015/2016 · 10 Jornadas) | Python · Power Query · Power BI · StatsBomb | StatsBomb Open Data · LaLiga 2015-2016 (10 partidos) | `Informe_Tactico_Malaga_Betis_LaLiga 2015-2016.pdf` |
| 9 | Informe Táctico Sevilla FC (LaLiga 2015-2016 · Unai Emery) | Análisis Táctico · Datos y Video | Sevilla FC · LaLiga 2015-2016 (Jornada 29 · 48 pts) | `informe_sevilla_fc_laliga_2015_2016.pdf` |
| 10 | PFM: El Scouting de Qatar 2022 al Descubierto (BEPRO · Streamlit · ML) | Python · Streamlit · scikit-learn · mplsoccer · plotly | BEPRO Qatar 2022 (64 partidos, 842 jugadores) + Kaggle 5 Ligas 22/23 | `pfm_scouting_qatar_2022_bepro_streamlit_ml.pdf` |
| 11 | Análisis de Rendimiento y Resultados del Sevilla FC en LaLiga (Ene – Mar 2024) | Python · pandas · Visualización | `opta_eventing.xlsx` (Sevilla FC · 10 partidos, 2024-01-08 a 2024-03-18) | `analisis_sevilla_fc_laliga_2024.pdf` |

### Detalle de los proyectos más recientes

- **8 · Python & Power BI · Málaga CF vs Real Betis (2015/2016):** Informe táctico tras 10 jornadas sobre StatsBomb Open Data con extracción en Python, transformación en Power Query y dashboard interactivo en Power BI: Real Betis con 12 puntos (40,0 %), 10 goles a favor y 16 recibidos, Rubén Castro con 6 goles frente a 2,73 xG, pérdidas en iniciación del Betis (Westermann 9, Vargas 8, Bruno 7, Piccini 6) y pérdidas propias del Málaga en laterales (Rosales 14, Boka 10, Angeleri 8, Weligton 7) para definir el plan de partido.
- **9 · Táctica & Datos · Sevilla FC (LaLiga 2015-2016):** Informe del Sevilla FC de Unai Emery (5.º en jornada 29 con 48 puntos, 43 GF y 31 GC) en estructura 1-4-2-3-1, abarcando métricas de recuperaciones, pases, tiros y mapas en el campo, roles clave (Sergio Rico, Banega, N'Zonzi, Carriço, Rami, Trémoulinas, Gameiro, Llorente), fases del juego, transiciones y ABP ofensivas/defensivas.
- **10 · PFM · El Scouting de Qatar 2022 al Descubierto:** Aplicación interactiva en Streamlit sobre datos BEPRO de Qatar 2022 (limpieza dinámica, normalización espacial a 120×80 yardas y segmentación por periodo) dividida en 6 áreas (*General*, *Equipos*, *Comparativa Selecciones*, *Jugadores*, *Comparativa Jugadores* y *Scouting*), con rating por Z-Score normalizado por 90 minutos y demarcación, y buscador de clones mediante *KMeans* sobre las 5 grandes ligas 2022/2023.
- **11 · Python & Eventing · Sevilla FC en LaLiga (Ene – Mar 2024):** Análisis de eventos y cálculo de resultados, goles y puntos del Sevilla FC en 10 partidos de LaLiga entre el 8 de enero y el 18 de marzo de 2024 (`opta_eventing.xlsx`), con balance de 2 victorias (20,0 %), 3 empates (30,0 %) y 5 derrotas (50,0 %), 9 puntos de 30 posibles y 12 goles a favor por 19 en contra (`golaverage` de -7).

## Estructura del repositorio

- `index.html`: Portafolio web interactivo con índice desplegable y visores de proyectos.
- `analisis_sevilla_fc_laliga_2024.pdf`: Informe en PDF sobre el rendimiento y resultados del Sevilla FC en LaLiga (enero – marzo de 2024).
- `pfm_scouting_qatar_2022_bepro_streamlit_ml.pdf`: Presentación/memoria del Proyecto Fin de Máster sobre Qatar 2022, BEPRO, Streamlit y Machine Learning.
- `informe_sevilla_fc_laliga_2015_2016.pdf`: Informe táctico del Sevilla FC (LaLiga 2015-2016).
- `Informe_Tactico_Malaga_Betis_LaLiga 2015-2016.pdf`: Informe táctico de scouting Málaga CF vs Real Betis (LaLiga 2015/2016).
- `analisis_pases_barcelona_final_ucl_2009.ipynb` y `analisis_pases_barcelona_final_ucl_2009.pdf`: Notebook y memoria/informe de la red de pases del FC Barcelona en la Final de Champions League 2009.
- `final-champions-2013-2014-python.pdf`: Análisis táctico y visualizaciones de la Final de Champions League 2013-2014.
- `practica-m4t1-python-laliga-20-21.ipynb` y `practica-m4t1-python-laliga-20-21.pdf`: Notebook y memoria de análisis de eventos y mapas de goles en LaLiga 2020-2021.
- `laliga-24-25-databricks.pdf`, `practica-m2-pyspark-laliga-24-25.pdf`, `practica-m3t1-mysql-laliga-17-18.pdf`, `practica-m3t2-mongodb-laliga-18-19.pdf`: Memorias e informes de prácticas anteriores.
- `foto-perfil.jpg`: Imagen de perfil del portafolio.
