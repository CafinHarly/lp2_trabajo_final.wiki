El archivo [`app.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/app.py) es el componente de Backend que actúa como el servidor y motor lógico de tu proyecto. Su función principal es recibir el archivo de datos unificado y convertirlo en una experiencia web dinámica e interactiva.

# Configuración y Mapeo de Identidad 💡 

```
app = Flask(__name__)

DATASET_PATH = "dataset_final_peliculas.csv"

LOGOS_URL = {
    "Netflix": "https://upload.wikimedia.org/wikipedia/commons/0/08/Netflix_2015_logo.svg",
    "Amazon Prime Video": "https://upload.wikimedia.org/wikipedia/commons/f/f1/Prime_Video.png",
    "Disney Plus": "https://upload.wikimedia.org/wikipedia/commons/3/3e/Disney%2B_logo.svg",
    "Max": "https://upload.wikimedia.org/wikipedia/commons/c/ce/Max_logo.svg",
    "HBO Max": "https://upload.wikimedia.org/wikipedia/commons/c/ce/Max_logo.svg",
    "Apple TV Plus": "https://upload.wikimedia.org/wikipedia/commons/2/28/Apple_TV_Plus_Logo.svg",
    "Star Plus": "https://upload.wikimedia.org/wikipedia/commons/7/71/Star%2B_logo.svg",
    "Paramount Plus": "https://upload.wikimedia.org/wikipedia/commons/a/a5/Paramount_Plus.svg",
    "Claro video": "https://iconlogovector.com/uploads/images/2024/09/lg-66dc4e9a0be2b-Claro-video.webp",
    "MovistarTV": "https://upload.wikimedia.org/wikipedia/commons/d/d5/Movistar_Play_logo.png",
    "Movistar Play": "https://upload.wikimedia.org/wikipedia/commons/d/d5/Movistar_Play_logo.png",
    "Google Play Movies": "https://upload.wikimedia.org/wikipedia/commons/d/d7/Google_Play_Movies_%26_TV_logo.svg",
    "YouTube": "https://upload.wikimedia.org/wikipedia/commons/0/09/YouTube_full-color_icon_%282017%29.svg",
    "DIRECTV GO" : "https://logodownload.org/wp-content/uploads/2021/04/dgo-logo-0.png"
}
```
- Se inicializa la instancia del servidor para manejar rutas
- Diccionario de Logos (`LOGOS_URL`) : Define una biblioteca de enlaces a los logotipos oficiales de las plataformas de streaming (Netflix, Disney+, Max, etc.). Esto permite que la web no solo muestre texto, sino los iconos reales de las empresas.

# Procesamiento de datos dinámicos ⚙️ 
```
def procesar_plataformas(texto_plataformas):
    """
    Convierte 'Netflix, Amazon' en una lista de objetos con url de logo.
    """
    # Si es nulo o dice "No disponible", devolvemos lista vacía
    if pd.isna(texto_plataformas) or str(texto_plataformas).strip() in ["No disponible", ""]:
        return []
        
    lista_resultado = []
    nombres = [p.strip() for p in str(texto_plataformas).split(",")]
    
    for nombre in nombres:
        # BUSCAMOS SOLO SI EXISTE EN EL DICCIONARIO
        if nombre in LOGOS_URL:
            lista_resultado.append({
                "nombre": nombre, 
                "logo": LOGOS_URL[nombre]
            })
        # Si no está en el diccionario, no hacemos nada (evitamos el signo de ?)
            
    return lista_resultado
```
