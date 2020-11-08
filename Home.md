# **# PRÁCTICAS WEB SCRAPING - COMPONENTES DE PC**
# ComponentesPC_Scraper

## Español

## Descripción
Este proyecto corresponde a la Práctica 1 de WEB SCRAPING de la asignatura "_Tipología y ciclo de vida de los datos_" del máster de "_Ciencia de datos_" de la Universitat Oberta de Catalunya (UOC). 
Aplica técnicas de WEB SCRAPING en Python para generar un dataSet (en formato csv) como resultado de extraer productos relativos a Componentes de PC que se pueden obtener de los siguientes proveedores:
* 	PC Componentes (https://www.pccomponentes.com/)
* 	PC Box (https://www.pcbox.com/)

Las categorías que se consideran son:
* 	Placas Base.
* 	Procesadores
* 	Memorias RAM
* 	Discos (duros y SSD)
* 	Torres (Cajas)
* 	Tarjetas gráficas
* 	Tarjetas de sonido
* 	Fuentes de alimentación


## Miembros del Equipo
Los miembros del equipo son Javier López Calderón y José M Cano Hernández.

## Carpetas y Ficheros - Contenido
A nivel de carpetas y ficheros destacamos:
* 	Carpeta dataSet contiene el dataSet (**fichero dataset.csv** en formato csv) unificado que se han generado con la ejecución del Scraping.
* 	PDF contiene un documento con la descipción del proyecto.
* 	src-Python contiene los ficheros fuente en Python:
>         scrap_pcc.py: Realiza el scraping de _PC Componentes_.
>         webScrapingPcBox.py: Realiza el scraping de _PC Box_.
>         properties.config: Fichero de configuración solamente utilizado por script webScrapingPcBox.py.
>         dataset_join.py: unifica los ficheros csv generados por ambos scripts para conseguir el dataSet.csv mencionado.
* 	src-Notebook contiene los mismos ficheros que carpeta anterior pero en Python Note book para ser ejecutado con la herramienta Anaconda:
>         scrap_pcc.ipynb: Realiza el scraping de _PC Componentes_.
>         webScrapingPcBox.ipynb: Realiza el scraping de _PC Box_.
>         properties.config: Fichero de configuración solamente utilizado por script webScrapingPcBox.ipynb.
>         dataset_join.ipynb: unifica los ficheros csv generados por ambos scripts para conseguir el dataSet.csv mencionado.

Para ejecutar el script es necesario instalar los siguientes módulos:
```
pip3 install requests 
pip3 install beautifulsoup
pip install pandas
pip3 instal selenium

```
------------------------------------------------------------------------------------------------
DETALLE DEL PROCESO: El proceso de Scraping de los dos Web Sites mencionados consta de scripts que se ejecutan de forma separada, generando un dataset parcial relativo al proveedor y al momento de la ejecución. 
Opcionalmente, se puede ejecutar el script _dataset_join.py_ para la unificación de csv.

Para PC COMPONENTES - En src-Python:
El script se debe ejecutar de la siguiente manera:
```
python scrap_pcc.py
```
------------------------------------------------------------------------------------------------

Para PC BOX - En src-Python:
_webScrapingPcBox.py_
_properties.config_

El script se debe ejecutar de la siguiente manera:
```
python webScrapingPcBox.py
```
Respecto al fichero _properties.config_, solo aplica para PC BOX. 
Contiene comentarios de las variables utilizadas.
Destacamos las 2 siguientes:
* companyUrl: Lista de páginas sobre las que hacer Web Scraping.
* category: Lista de categorías asociadas a companyUrl.
* csvName: Nombre del dataset parcial que se generará para una ejecución particular.



## English


