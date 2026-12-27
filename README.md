# Sports Analytics Portfolio · Jaime Salado Muñoz

Portafolio de **Análisis de Datos e IA aplicada al deporte** (Fútbol, Scouting, Análisis Táctico y Rendimiento), con índice interactivo, filtrado por procedencia y visores PDF integrados en `index.html`.

## Sobre mí

- **Data & BI Engineering:** Formado en SMR, ASIR y Máster FP en Inteligencia Artificial y Big Data. BI Engineering Associate en Accenture participando en proyectos para clientes como BBVA, AGBAR y GISS.
- **Fútbol desde dentro:** Experiencia en club desde encargo de material, delegado y segundo entrenador senior hasta dirigir cantera en el Conil C.F.
- **Especialización deportiva:** Máster en Big Data Deportivo y Máster en IA Aplicada al Deporte (Sports Data Campus) · IA aplicada al Análisis y Modelo de Juego (Athletic Club Football Center) · Scouting, Análisis Táctico y MBA en Football Management (AFEC & BeMagistral) · Licencia UEFA B.

## Proyectos y prácticas

| # | Proyecto | Procedencia | Stack / Entorno | Dataset / Contexto | Archivo(s) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Radiografía ofensiva y juego aéreo en LaLiga 24/25 | SDC · Big Data Deportivo | Databricks · Visualización | `laliga202425.csv` (1ª División, 2024-2025) | `laliga-24-25-databricks.pdf` |
| 2 | Análisis de Datos LaLiga 2024-2025 con PySpark en Databricks | SDC · Big Data Deportivo | PySpark · Spark SQL · Databricks | `laliga202425.csv` (617 jugadores · 83 columnas) | `practica-m2-pyspark-laliga-24-25.pdf` |
| 3 | Consultas SQL sobre Datos de Fútbol con MySQL (LaLiga 17/18) | SDC · Big Data Deportivo | SQL · MySQL | `mod3_football_data` (LaLiga SP1, 2017-2018 · 380 partidos) | `practica-m3t1-mysql-laliga-17-18.pdf` |
| 4 | Consultas sobre Datos de Fútbol con MongoDB (LaLiga 18/19) | SDC · Big Data Deportivo | NoSQL · MongoDB | `temporada1819` (LaLiga SP1, 2018-2019 · 380 documentos) | `practica-m3t2-mongodb-laliga-18-19.pdf` |
| 5 | Análisis de Eventos y Mapas de Goles en LaLiga (2020-2021) con Python | SDC · Big Data Deportivo | Python · pandas · matplotlib · seaborn | `eventos_2020_2021.csv` (LaLiga, 2020-2021) | `practica-m4t1-python-laliga-20-21.ipynb` / `.pdf` |
| 6 | Análisis Táctico Final Champions League 2013-2014 (Real Madrid 4-1 Atlético) | SDC · Big Data Deportivo | Python · StatsBomb · mplsoccer | StatsBomb Open Data · Final UCL 2013-2014 (Lisboa) | `final-champions-2013-2014-python.pdf` |
| 7 | Red de Pases del FC Barcelona en la Final de Champions League 2009 | SDC · Big Data Deportivo | Python · StatsBomb · mplsoccer | StatsBomb Open Data · Final UCL 2009 (FC Barcelona) | `analisis_pases_barcelona_final_ucl_2009.ipynb` / `.pdf` |
| 8 | Análisis de Scouting Málaga CF vs Real Betis (LaLiga 2015/2016 · 10 Jornadas) | SDC · Big Data Deportivo | Python · Power Query · Power BI · StatsBomb | StatsBomb Open Data · LaLiga 2015-2016 (10 partidos) | `Informe_Tactico_Malaga_Betis_LaLiga2015-2016.pdf` |
| 9 | Informe Táctico Sevilla FC (LaLiga 2015-2016 · Unai Emery) | SDC · Big Data Deportivo | Análisis Táctico · Datos y Video | Sevilla FC · LaLiga 2015-2016 (Jornada 29 · 48 pts) | `informe_sevilla_fc_laliga_2015_2016.pdf` |
| 10 | PFM: El Scouting de Qatar 2022 al Descubierto (BEPRO · Streamlit · ML) | SDC · Big Data Deportivo | Python · Streamlit · scikit-learn · mplsoccer · plotly | BEPRO Qatar 2022 (64 partidos, 842 jugadores) + Kaggle 5 Ligas 22/23 | `pfm_scouting_qatar_2022_bepro_streamlit.pdf` / `pfm_scouting_qatar_2022_bepro_streamlit_ml.pdf` |
| 11 | Análisis de Rendimiento y Resultados del Sevilla FC en LaLiga (Ene – Mar 2024) | AFECFA | Python · pandas · Visualización | `opta_eventing.xlsx` (Sevilla FC · 10 partidos, 2024-01-08 a 2024-03-18) | `analisis_sevilla_fc_laliga_2024.pdf` |
| 12 | Análisis RFEF Temporada 2024-2025: Pipeline End-to-End y Power BI | SDC · IA Aplicada al Deporte | Python · API-Football v3 · MySQL · Power BI & DAX | 27 competiciones · 8.682 partidos · 498 clubes · 540 goleadores | `analisis_rfef_2024_2025_api_football.pdf` |

## Estructura del repositorio

- `index.html`: Portafolio web interactivo con filtro por procedencia, índice desplegable y visores PDF bajo demanda.
- `analisis_rfef_2024_2025_api_football.pdf`: Pipeline end-to-end, modelo MySQL y cuadro de mando en Power BI para competiciones RFEF 2024-2025.
- `analisis_sevilla_fc_laliga_2024.pdf`: Informe en PDF sobre el rendimiento y resultados del Sevilla FC en LaLiga (enero – marzo de 2024).
- `pfm_scouting_qatar_2022_bepro_streamlit.pdf` y `pfm_scouting_qatar_2022_bepro_streamlit_ml.pdf`: Presentación y memoria del Proyecto Fin de Máster sobre Qatar 2022, BEPRO, Streamlit y Machine Learning.
- `informe_sevilla_fc_laliga_2015_2016.pdf`: Informe táctico del Sevilla FC (LaLiga 2015-2016).
- `Informe_Tactico_Malaga_Betis_LaLiga2015-2016.pdf`: Informe táctico de scouting Málaga CF vs Real Betis (LaLiga 2015/2016).
- `analisis_pases_barcelona_final_ucl_2009.ipynb` y `analisis_pases_barcelona_final_ucl_2009.pdf`: Notebook y memoria/informe de la red de pases del FC Barcelona en la Final de Champions League 2009.
- `final-champions-2013-2014-python.pdf`: Análisis táctico y visualizaciones de la Final de Champions League 2013-2014.
- `practica-m4t1-python-laliga-20-21.ipynb` y `practica-m4t1-python-laliga-20-21.pdf`: Notebook y memoria de análisis de eventos y mapas de goles en LaLiga 2020-2021.
- `laliga-24-25-databricks.pdf`, `practica-m2-pyspark-laliga-24-25.pdf`, `practica-m3t1-mysql-laliga-17-18.pdf`, `practica-m3t2-mongodb-laliga-18-19.pdf`: Memorias e informes de prácticas anteriores.
- `foto-perfil.jpg`: Imagen de perfil del portafolio.
