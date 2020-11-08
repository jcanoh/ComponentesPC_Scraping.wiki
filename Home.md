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

## Carpetas - Contenido
A nivel de carpetas, destacamos:
* 	dataSet contiene los ficheros csv que se han generado con la ejecución del Scraping.
* 	PDF contiene un documento con la descipción del proyecto.
* 	src-Python contiene los ficheros fuente en Python.
* 	src-Notebook contiene los ficheros en Python Note book para ser ejecutado con la herramienta Anaconda.

Para ejecutar el script es necesario instalar la siguientes módulos:
```
pip3 install requests 
pip3 install beautifulsoup

```
------------------------------------------------------------------------------------------------
Fichero Fuente: El proceso de Scraping de los dos Web Sites mencionados consta de los siguientes archivos que se ejecutan de forma separada:

Para PC COMPONENTES:




------------------------------------------------------------------------------------------------

Para PC BOX - En src-Python:
webScrapingPcBox.py
properties.config

El script se debe ejecutar de la siguiente manera:
```
python webScrapingPcBox.py
```

Para PC BOX - En src-Notebook:
webScrapingPcBox.ipynb
properties.config


Respecto al fichero properties.config, solo aplica para PC BOX. 
Contiene comentarios de las variables utilizadas.
Destacamos las 2 siguientes:
* companyUrl: Lista de páginas sobre las que hacer Web Scraping.
* category: Lista de categorías asociadas a companyUrl.



## English


