El archivo [`fuente2.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/fuente2.py) es el punto de partida de todo el ecosistema. Su función es "sembrar" los datos iniciales, buscando películas y obteniendo sus identificadores únicos. A diferencia de la Fuente 1 (que usa directamente un sitio web), esta fuente utiliza una API (Application Programming Interface), que es una forma oficial y estructurada de pedir datos a un servidor.

# Parámetros de búsqueda ⚙️ 
```
API_KEY = "69d810ef"
BASE_URL = "https://www.omdbapi.com/"

KEYWORDS_GENERALES = [
    "love", "war", "dark", "star", "life","world", "game", "last"
]

MAX_PELICULAS = 70 

def buscar_peliculas_generales(keywords, paginas=1):
    imdb_ids = set()
    print("🔍 Paso 1: Buscando IDs de películas en la API...")

    for kw in keywords:
        if len(imdb_ids) >= MAX_PELICULAS:
            break
        
        print(f"   -> Buscando por palabra clave: '{kw}'")
        for page in range(1, paginas + 1):
            params = {
                "s": kw,
                "type": "movie",
                "page": page,
                "apikey": API_KEY
            }

            try:
                response = requests.get(BASE_URL, params=params)
                data = response.json()

                if data.get("Response") == "True":
                    for item in data["Search"]:
                        imdb_ids.add(item["imdbID"])
                else:
                    break
            except Exception as e:
                print(f"      Error en búsqueda: {e}")

            time.sleep(0.3)

    print(f"✅ Se encontraron {len(imdb_ids)} IDs únicos.\n")
    return list(imdb_ids)
```
## Parámetros
- `API_KEY = "69d810ef"` : Es la "llave" de acceso para que el servidor de OMDb nos reconozca.
- `KEYWORDS_GENERALES` : Una lista de palabras ("love", "war", "star", etc.) que el script usará para encontrar películas variadas.
- `MAX_PELICULAS = 70` : Establece el límite de tu dataset para que la extracción no sea infinita.
## Búsqueda de IDs
La función `buscar_peliculas_generales` se encarga de recolectar los códigos de identidad de las películas.
- `params = {"s": kw, ...}` : Envía la palabra clave a la API para buscar títulos que la contengan.
- `imdb_ids.add(item["imdbID"])` : El dato más importante. Guarda el `imdbID` (ej: `tt0076759`), que es el código único universal de cada película.
- `time.sleep(0.3)` : Una pequeña pausa para no saturar el servidor de la API y evitar que bloqueen la llave.

# Extracción de detalles 🔍 
Una vez que tiene los IDs, la función obtener_detalle_peliculas pide la información completa de cada una.
```
def obtener_detalle_peliculas(imdb_ids):
    registros = []
    total_a_procesar = min(len(imdb_ids), MAX_PELICULAS)
    
    print(f"🚀 Paso 2: Extrayendo detalles de {total_a_procesar} películas...")

    for i, imdb_id in enumerate(imdb_ids):
        if i >= MAX_PELICULAS:
            break

        params = {
            "i": imdb_id,
            "apikey": API_KEY
        }

        try:
            response = requests.get(BASE_URL, params=params)
            data = response.json()

            if data.get("Response") == "True":
                registros.append({
                    "imdb_id": data["imdbID"],
                    "titulo": data["Title"],
                    "anio": data["Year"],
                    "genero": data["Genre"],
                    "rating_imdb": float(data["imdbRating"]) if data["imdbRating"] != "N/A" else None
                })
                # Esto te permite ver el progreso en VS Code
                print(f"   [{i+1}/{total_a_procesar}] Procesado: {data['Title']}")
        except Exception as e:
            print(f"      Error al obtener detalle de {imdb_id}: {e}")

        time.sleep(0.3)

    return pd.DataFrame(registros)
```
## Información por pelicula
- `params = {"i": imdb_id, ...}` : Ya no busca por palabra, sino que pide "los detalles de esta película específica" usando su ID.
- `registros.append({...})` : Crea un diccionario con el título, año, género y el rating (calificación) de la película.
- `pd.DataFrame(registros)` : Convierte toda la lista de películas en una tabla organizada de Pandas.

# Ejecución y guardado 🏹 
```
if __name__ == "__main__":
    start_time = time.time() # Para medir cuánto tarda
    
    ids = buscar_peliculas_generales(KEYWORDS_GENERALES)
    df_api = obtener_detalle_peliculas(ids)

    # Guardar el archivo
    df_api.to_csv("datos_peliculas_generales_omdb.csv", index=False)

    print("\n" + "="*30)
    print("✨ ¡EXTRACCIÓN EXITOSA!")
    print(f"📊 Total: {len(df_api)} películas guardadas.")
    print(f"🕒 Tiempo total: {round(time.time() - start_time, 2)} segundos.")
    print("="*30)
    print(df_api.head())
```
- `ids = buscar_peliculas_generales(...)` : Llama a la primera función para obtener la lista de IDs.
- `df_api = obtener_detalle_peliculas(ids)` : Pasa esos IDs a la segunda función para obtener los datos finales.
- `df_api.to_csv("datos_peliculas_generales_omdb.csv", ...)` : Guarda todo en el archivo CSV que luego leerán la Fuente 1 y la Fuente 4.