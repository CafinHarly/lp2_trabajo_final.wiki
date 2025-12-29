La Fuente 3 ([`FuenteN3.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/FuenteN3.py)) es diferente a las anteriores porque no consulta una API en tiempo real ni hace scraping; su función es procesar un dataset estático masivo (Big Data) proveniente de Kaggle para aportar la información financiera.
# Extracción de la información 💰 
```
def preparar_fuente_3():
    print("--- Iniciando Proceso de Fuente 3 (Archivo Estático) ---")

    # 1. Descargar el dataset (esto detecta si ya existe para no repetir)
    # Se descarga en una carpeta oculta de tu usuario (cache)
    try:
        path = kagglehub.dataset_download("rounakbanik/the-movies-dataset")
        print(f"Dataset localizado en: {path}")
    except Exception as e:
        print(f"Error al descargar: {e}")
        return

    # 2. Definir el archivo específico que queremos (el de metadatos)
    archivo_origen = os.path.join(path, "movies_metadata.csv")
    
    # 3. Leer los datos con Pandas
    # low_memory=False evita advertencias por columnas con datos mixtos
    print("Leyendo archivo original...")
    df = pd.read_csv(archivo_origen, low_memory=False)

    # 4. Seleccionar solo las columnas interesantes para tu análisis
    # Esto hace que tu Fuente 3 sea más limpia y profesional
    columnas_seleccionadas = [
        'id', 'title', 'budget', 'revenue', 
        'release_date', 'vote_average', 'vote_count', 'popularity'
    ]
    
    # Filtramos el dataframe
    df_final = df[columnas_seleccionadas].copy()

    # 5. Limpieza básica: Eliminar filas sin título o sin fecha
    df_final.dropna(subset=['title', 'release_date'], inplace=True)

    # 6. GENERAR EL CSV PARA TU ANÁLISIS
    # Este es el archivo que entregarás o procesarás después
    nombre_salida = "fuente_3_peliculas_limpio.csv"
    df_final.to_csv(nombre_salida, index=False, encoding='utf-8')
    
    print(f"\n¡Éxito! Se ha generado el archivo: {os.path.abspath(nombre_salida)}")
    print(f"Total de registros procesados: {len(df_final)}")
    print("\nPrimeras 5 filas del nuevo archivo:")
    print(df_final.head())

if __name__ == "__main__":
    preparar_fuente_3()
```
- `kagglehub.dataset_download(...)` : Utiliza una librería especializada para conectarse a Kaggle y bajar el dataset "The Movies Dataset".
- `os.path.join(path, "movies_metadata.csv")` : Localiza el archivo específico de metadatos dentro de la carpeta descargada.
- `pd.read_csv(..., low_memory=False)` : Carga el archivo usando Pandas. El parámetro `low_memory=False` es vital aquí porque este archivo es muy grande y contiene columnas con tipos de datos mixtos que podrían dar error de otra forma.
- `columnas_seleccionadas` : Es una lista para filtrar solo ciertos datos
- `df_final.dropna(...)` : Elimina cualquier fila que no tenga título o fecha de estreno, asegurando que los datos que pasen a la siguiente etapa sean de alta calidad.  
Para finalizar, se guarda el resultado procesado
- `nombre_salida = "fuente_3_peliculas_limpio.csv"` : Crea un archivo nuevo, mucho más ligero y fácil de leer que el original de Kaggle.
- `encoding='utf-8'` : Asegura que los caracteres especiales (como tildes o la letra ñ) se guarden correctamente.
