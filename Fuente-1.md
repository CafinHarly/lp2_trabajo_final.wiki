# 1. Configuración del agente 🔧  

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

# 2. Búsqueda de información 🔍 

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

