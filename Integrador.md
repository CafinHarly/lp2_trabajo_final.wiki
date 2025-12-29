El archivo [`integrador.py`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/integrador.py) es el "puente final" del proyecto. Su misión es unir el mundo de las APIs y el Scraping (Fuentes 1, 2 y 4) con el mundo de los datos financieros de Kaggle (Fuente 3) para crear el archivo definitivo que usará la aplicación web.

# Normalización de títulos 🗃️ 
```
def limpiar_texto(texto):
    """Limpia títulos para maximizar coincidencias"""
    if pd.isna(texto): return ""
    texto = str(texto).lower()
    for char in [".", ":", ",", "-", "(", ")", "'"]:
        texto = texto.replace(char, "")
    return texto.strip()
```
- `limpiar_texto(texto)` : Esta función convierte los títulos a minúsculas y elimina signos de puntuación como puntos, comas o paréntesis.
# Preparación de datos y unión 🔑 
```
def ejecutar_integracion():
    print("--- Procesando integración final de fuentes ---")
    try:
    # 1. Cargar fuentes
        df_f1_f2_f4= pd.read_csv("datos_integrados_124.csv")
        df_f3 = pd.read_csv("fuente_3_peliculas_limpio.csv")
    except FileNotFoundError as e:
        print(f"[ERROR] No se encontró el archivo necesario: {e.filename}")
        return
    # 2. Pre-limpieza de llaves de unión
    df_f1_f2_f4['key'] = df_f1_f2_f4['titulo'].apply(limpiar_texto)
    df_f3['key'] = df_f3['title'].apply(limpiar_texto)

    # 3. Eliminar duplicados en la Fuente 3 para evitar filas extra
    df_f3 = df_f3.drop_duplicates(subset=['key'])

    # 4. Unión (Merge)
    df_final = pd.merge(
        df_f1_f2_f4, 
        df_f3[['key', 'budget', 'revenue']], 
        on='key', 
        how='left'
    )

    # 5. TRATAMIENTO DE DATOS VACÍOS (Aquí es donde evitamos el WTF)
    df_final.loc[df_final['budget'] == 0, 'budget'] = None
    df_final.loc[df_final['revenue'] == 0, 'revenue'] = None

    # Limpiamos la columna auxiliar
    df_final.drop(columns=['key'], inplace=True)

    # 6. GUARDAR
    nombresalida = "dataset_final_peliculas.csv"
    df_final.to_csv(nombresalida, index=False)

    # Reporte de calidad para tu informe
    encontrados = df_final['budget'].notna().sum()
    print(f"Integración completada para {encontrados} de {len(df_final)} películas.")
    print("Datos cruzados correctamente.")
    print(f"Archivo generado: {nombresalida}")    
if __name__ == "__main__":
    ejecutar_integracion()
```
## Carga y Preparación
```
    # 1. Cargar fuentes
        df_f1_f2_f4= pd.read_csv("datos_integrados_124.csv")
        df_f3 = pd.read_csv("fuente_3_peliculas_limpio.csv")
    except FileNotFoundError as e:
        print(f"[ERROR] No se encontró el archivo necesario: {e.filename}")
        return
    # 2. Pre-limpieza de llaves de unión
    df_f1_f2_f4['key'] = df_f1_f2_f4['titulo'].apply(limpiar_texto)
    df_f3['key'] = df_f3['title'].apply(limpiar_texto)

    # 3. Eliminar duplicados en la Fuente 3 para evitar filas extra
    df_f3 = df_f3.drop_duplicates(subset=['key'])
```
- Carga de archivos : Lee [`datos_integrados_124.csv`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/datos_integrados_124.csv) (el resultado de las APIs y Scraping) y [`fuente_3_peliculas_limpio.csv`](https://raw.githubusercontent.com/CafinHarly/lp2_trabajo_final/refs/heads/main/fuente_3_peliculas_limpio.csv) (el resultado de Kaggle).
- Creación de la columna `key` : Aplica la limpieza de texto a ambos archivos para crear una columna común que sirva de enlace.
- `drop_duplicates` : Elimina registros repetidos en la Fuente 3 para evitar que una película se duplique al momento de la unión.

## Unión, limpieza y guardado
```
    # 4. Unión (Merge)
    df_final = pd.merge(
        df_f1_f2_f4, 
        df_f3[['key', 'budget', 'revenue']], 
        on='key', 
        how='left'
    )

    # 5. TRATAMIENTO DE DATOS VACÍOS (Aquí es donde evitamos el WTF)
    df_final.loc[df_final['budget'] == 0, 'budget'] = None
    df_final.loc[df_final['revenue'] == 0, 'revenue'] = None

    # Limpiamos la columna auxiliar
    df_final.drop(columns=['key'], inplace=True)

    # 6. GUARDAR
    nombresalida = "dataset_final_peliculas.csv"
    df_final.to_csv(nombresalida, index=False)

    # Reporte de calidad para tu informe
    encontrados = df_final['budget'].notna().sum()
    print(f"Integración completada para {encontrados} de {len(df_final)} películas.")
    print("Datos cruzados correctamente.")
    print(f"Archivo generado: {nombresalida}")  
```
- `pd.merge(..., how='left')` ; Realiza una unión de tipo "izquierda". Esto significa que conserva todas las películas que se encontró originalmente en las APIs y busca si existe información financiera para ellas en el archivo de Kaggle.
- `df_f3[['key', 'budget', 'revenue']]` : Trae las columnas de presupuesto (budget) y recaudación (revenue) de la Fuente 3.
- `df_final.loc[df_final[...] == 0, '...'] = None` : Si hay valores con `0` los cambia por `None` tanto en presupuesto como en recaudación
- `df_final.drop(columns=['key'], inplace=True)` : Una vez hecha la unión, borra la columna de limpieza de texto para dejar el archivo final impecable.
- `df_final.to_csv(nombresalida, index=False)` : Guarda el archivo final como [`dataset_final_peliculas.csv`](https://github.com/CafinHarly/lp2_trabajo_final/blob/main/dataset_final_peliculas.csv)