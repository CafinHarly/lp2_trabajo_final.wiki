El archivo [`fuente1_Scraping_Duro.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/fuente1_Scraping_Duro.py) es el encargado de realizar el Web Scraping, una técnica para extraer información directamente de la interfaz visual de una página web cuando no existe una API disponible para obtener ese dato específico.
# Configuración del agente 🔧  

```
def configurar_driver():
    chrome_options = Options()
    chrome_options.add_argument("--headless")
    chrome_options.add_argument("--disable-blink-features=AutomationControlled")
    # User-agent real para evitar bloqueos
    chrome_options.add_argument("user-agent=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36")
    
    driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=chrome_options)
    # Elimina la huella de 'navigator.webdriver'
    driver.execute_script("Object.defineProperty(navigator, 'webdriver', {get: () => undefined})")
    return driver
```
Este bloque prepara el agente que navegará por internet para recopilar la información

- `chrome_options = Options()` : Crea un objeto para configurar  el comportamiento de Google Chrome
  + `--headless` : Permite que el navegador se ejecute en segundo plano sin abrir una ventana visual.
- `webdriver.Chrome(...)` : Instala y lanza el controlador de Chrome automáticamente usando `ChromeDriverManager`.

# Búsqueda de información 🔍 

```
def scrapear_plataformas(driver, titulo):
    url = f"https://www.justwatch.com/pe/buscar?q={titulo.replace(' ', '%20')}"
    try:
        driver.get(url)
        time.sleep(4) # Espera crucial para que carguen los logos

        soup = BeautifulSoup(driver.page_source, "html.parser")
        
        # Buscamos la primera tarjeta de película
        item = soup.find("div", class_="title-list-grid__item")
        if not item:
            return "No encontrada"

        # Buscamos las imágenes de los proveedores (plataformas)
        # JustWatch usa el atributo 'alt' en las imágenes para el nombre de la plataforma
        imagenes = item.select("picture img")
        
        plataformas = []
        for img in imagenes:
            nombre = img.get("alt")
            # Filtramos para que solo guarde nombres de plataformas reales
            if nombre and nombre not in ["Poster", "Logo", titulo]:
                plataformas.append(nombre)

        # Limpiar duplicados
        res = ", ".join(sorted(list(set(plataformas))))
        return res if res else "Solo Alquiler/Compra"
    except:
        return "Error en conexión"
```
## Preparacion 
- `url = f".../buscar?q={titulo...}"` : Construye la dirección web de JustWatch Perú, reemplazando los espacios del título de la película por `%20` (formato URL estándar).
- `driver.get(url)` : Ordena al navegador que cargue esa página específica.
- `time.sleep(4)` : Es una pausa obligatoria. El sitio usa JavaScript para cargar los logos de las plataformas; si el código lee la página demasiado rápido, no encontrará nada porque aún no han "aparecido" en pantalla.

## Extracción de datos 
Una vez cargada la página, se extraen los datos del código HTML.
- `BeautifulSoup(driver.page_source, ...)` : Convierte el código fuente de la página web en un formato que Python puede analizar fácilmente.
- `soup.find("div", class_="...")` : Busca el primer cuadro de resultados (la película principal).
- `item.select("picture img")` : Localiza todas las imágenes dentro de ese cuadro, que corresponden a los logos de los servicios de streaming.

# Proceso y guardado ⚙️
```
if __name__ == "__main__":
    print("🎬 Iniciando Scraping de 70 títulos...")
    
    # Cargar los 70 de la Fuente 2
    df = pd.read_csv("datos_peliculas_generales_omdb.csv").head(70)
    
    driver = configurar_driver()
    resultados = []

    for i, fila in df.iterrows():
        print(f"🔍 [{i+1}/70] Analizando: {fila['titulo']}")
        plataformas = scrapear_plataformas(driver, fila['titulo'])
        resultados.append(plataformas)
        time.sleep(1) # Pausa de cortesía

    driver.quit()

    # Guardar integración Fuente 1 + Fuente 2
    df.to_csv("datos_integrados_f1_f2.csv", index=False)
    print("\n✅ Archivo 'datos_integrados_f1_f2.csv' generado con éxito.")
```
## Filtro de datos  
Este bloque decide qué información es útil y cuales no son relavantes.
- `img.get("alt")` : Extrae el texto alternativo de las imágenes. JustWatch coloca el nombre de la plataforma (ej. "Netflix") en este atributo.
- `", ".join(...)` : Junta todos los nombres encontrados (Netflix, Disney+, etc.) en una sola cadena de texto separada por comas.

## Comparación y unión 
Proceso para unir la fuente 1 y 2
- `pd.read_csv(...).head(70)` : Lee el archivo de la Fuente 2 y toma solo las primeras 70 películas para procesar.
- `df.to_csv(...)` : Guarda el resultado final en [`datos_integrados_f1_f2.csv`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/datos_integrados_f1_f2.csv), creando el primer vínculo oficial entre los datos de la fuente 1 y 2.