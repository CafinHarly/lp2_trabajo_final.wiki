Este sistema es una solución integral de Ciencia de Datos y Desarrollo Web diseñada para rastrear la salud financiera de las películas y su presencia en el ecosistema de streaming actual.
![Logotipo de PopcornDB](https://raw.githubusercontent.com/CafinHarly/lp2_trabajo_final/refs/heads/main/images/popcorndb_logo_light.png)

# Visión General 📌 

El proyecto surge de la necesidad de consolidar información dispersa en la web. Mientras que plataformas como **OMDb** ofrecen metadatos técnicos, **JustWatch** detalla la disponibilidad de streaming y **Kaggle** provee datos históricos financieros. Este sistema actúa como un puente que unifica estas fuentes en una única base de datos enriquecida para la toma de decisiones o análisis de mercado.

# Orden del proceso de datos 📊 

## 1. Extracción de datos base
[`fuente2.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/fuente2.py) : Es el primer paso obligatorio. Este script crea el archivo semilla `datos_peliculas_generales_omdb.csv` con los títulos y IDs de IMDb. Sin este archivo, los scripts de las fuentes 1 y 4 no sabrían qué películas buscar.
## 2. Enriquecimiento de datos
Una vez que tenemos la lista de peliculas ejecutamos las otras fuentes.
- [`fuente1_Scraping_Duro.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/fuente1_Scraping_Duro.py) : oma la lista de la Fuente 2 y realiza el scraping en JustWatch para obtener las plataformas de streaming, generando `datos_integrados_f1_f2.csv`.
- [`FuenteN3.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/FuenteN3.py) : Se puede ejecutar en cualquier momento de esta fase. Descarga y limpia el dataset financiero de Kaggle, generando `fuente_3_peliculas_limpio.csv`.
- [`fuente4.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/fuente4.py) : Utiliza el archivo de la Fuente 1+2 para buscar los pósters oficiales en TMDB y consolidar la información en `datos_integrados_124.csv`.
## 3. Integración final
[`integrador.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/integrador.py) : Este es el punto de unión. Toma los datos visuales y de streaming (`datos_integrados_124.csv`) y los cruza con los datos financieros de la Fuente 3. El resultado es el archivo maestro: `dataset_final_peliculas.csv`.
## 4. Visualización
[`app.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/app.py) : Finalmente, ejecutas la aplicación web. Este script lee el archivo maestro generado por el integrador para mostrar la interfaz interactiva con filtros y cálculos de rentabilidad.
