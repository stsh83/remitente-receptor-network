================================================================================
TÍTULO DEL CONJUNTO DE DATOS
Red de circulación de minerales de San Luis Potosí a la Ciudad de México (1618-1623)
================================================================================

1. INFORMACIÓN GENERAL
----------------------
Autor: Sergio Tonatiuh Serrano Hernández (Universidad Carlos III de Madrid)
ORCID: 0000-0001-9813-8101 (https://orcid.org/0000-0001-9813-8101)
DOI del conjunto de datos: 10.5281/zenodo.24760789 (https://doi.org/10.5281/zenodo.24760789)
Visualización web interactiva: https://stsh83.github.io/remitente-receptor-network/
Fecha de los datos históricos: 1618-1623
Idioma: Español

Publicación asociada:
Serrano Hernández, Sergio Tonatiuh (2018). "Comercio local, red global. El oro de 
San Luis Potosí en la primera mundialización de la economía". En: Antonio Ibarra 
Romero, Alvaro Alcántara López y Fernando Jumar (coords.), Actores sociales, 
redes de negocios y corporaciones en Hispanoamérica, siglos XVII-XIX (pp. 61-86). 
Ciudad de México: Universidad Nacional Autónoma de México (UNAM), Facultad de 
Economía / Bonilla Artigas Editores (Colección Pública histórica, 12).
ISBN: 978-607-8560-70-7 (Bonilla Artigas Editores) / 978-607-30-1115-0 (UNAM).

Financiación:
Proyecto "Globalización comercial, corporaciones y redes de negocios en 
Hispanoamérica en los siglos XVIII-XIX", financiado por Conacyt-SEP (Fondo 
Ciencia Básica), núm. CB-2011/168120.

2. DESCRIPCIÓN DEL CONJUNTO DE DATOS
------------------------------------
Este conjunto de datos contiene la red social dirigida y ponderada que reconstruye 
el trasiego de barras de plata y oro desde las minas de San Luis Potosí hacia la 
Ciudad de México entre 1618 y 1623, a partir de los registros de manifestación 
de minerales ante el alcalde mayor.

La red consta de 325 nodos (actores históricos) distribuidos en 75 componentes: 
un componente principal de 209 nodos ("contramercado") y 74 componentes menores 
de entre 1 y 5 nodos. Asimismo, se identifican los tres grupos mercantiles 
principales del núcleo k=3:
- Grupo 1: Santillana (círculo de Gabriel Santillana)
- Grupo 2: Lamadriz-Calar (élite mercantil novohispana)
- Grupo 3: Red Atlántica (tríada en torno a Simón Enríquez Báez)

3. DESCRIPCIÓN DE LOS ARCHIVOS
------------------------------
- RemitenteReceptor.txt
  Archivo original de la red en formato Pajek (.net). Incluye la lista de 325 
  vértices con sus coordenadas espaciales (x, y, z) y los arcos dirigidos y 
  ponderados (origen, destino, peso).

- nodos.csv
  Tabla en formato CSV (codificación UTF-8) con los 325 actores.
  Columnas:
    * id: Identificador numérico único del actor (1-325).
    * label: Nombre del actor histórico.
    * x, y: Coordenadas espaciales originales del grafo en Pajek.
    * group: Clasificación según los grupos mercantiles del núcleo k=3 o "Otros actores".

- aristas.csv
  Tabla en formato CSV (codificación UTF-8) con las relaciones de envío de minerales.
  Columnas:
    * source: ID del remitente (origen).
    * target: ID del receptor (destino).
    * weight: Peso de la relación (valor/volumen del mineral remitido).
    * self_loop: Booleano (True/False) que indica si el actor transportó su propio mineral.

- red.json
  Archivo en formato JSON con la estructura de nodos y aristas lista para su 
  consumo en aplicaciones web.

- convertir_red.py
  Script en Python (requiere únicamente librerías estándar) utilizado para 
  transformar RemitenteReceptor.txt en nodos.csv, aristas.csv y red.json.

- index.html
  Visor web interactivo basado en vis-network para explorar la red desde cualquier 
  navegador (desplegado en GitHub Pages).

4. INSTRUCCIONES DE USO
-----------------------
- Para exploración visual interactiva (público general): acceder directamente 
  desde cualquier navegador a https://stsh83.github.io/remitente-receptor-network/
- Para análisis en software de redes (Gephi, Cytoscape, R, Python): importar 
  directamente los archivos nodos.csv y aristas.csv, o abrir RemitenteReceptor.txt 
  en Pajek.
- Para visualización web local: ejecutar "python -m http.server 8000" en la 
  carpeta del proyecto y abrir http://localhost:8000 en el navegador.

5. LICENCIA Y CITACIÓN
----------------------
Licencia: Creative Commons Atribución 4.0 Internacional (CC BY 4.0).

Cita recomendada del conjunto de datos:
Serrano Hernández, Sergio Tonatiuh (2026). Red de circulación de minerales de 
San Luis Potosí a la Ciudad de México (1618-1623) [Dataset]. Zenodo. 
https://doi.org/10.5281/zenodo.24760789
