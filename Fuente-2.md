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
