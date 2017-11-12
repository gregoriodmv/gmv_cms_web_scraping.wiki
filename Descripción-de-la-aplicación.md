# 1. Requisitos previos

Para la correcta ejecución de la aplicación se necesitan los siguientes elementos:

* **Versión de Python instalada**. La aplicación se ha desarrollado en Python, versión 2.7.11, por lo que se recomienda tener instalada la misma versión para evitar incompatibilidades. Se puede obtener del siguiente enlace:

https://www.python.org/downloads/release/python-2711/

* **Paquete Selenium**. Paquete utilizado para automatizar la interacción con un explorador web desde Python. Si el programa *pip* está instalado en el sistema, se puede instalar *selenium* ejecutando siguiente comando desde una shell:

```{r chunk_1_1}
pip install -U selenium
```

El programa *pip* está disponible con versiones de Python 2 >= 2.7.9 o Python 3 >= 3.4

El siguiente link contiene información adicional sobre el paquete selenium:

https://pypi.python.org/pypi/selenium/3.7.0

* **Driver interacción con el explorador**. Selenium necesita un driver para poder interaccionar con un explorador. Para la aplicación se ha empleado Firefox como explorador y se ha utilizado el driver **geckodriver** en su versión **0.19.1**.

El driver geckodriver v0.19.1 puede descargarse del siguiente enlace:

https://github.com/mozilla/geckodriver/releases

# 2. Componentes de la aplicación.

A continuación se enumeran los archivos que forman la aplicación y una pequeña descripción de los componentes incluídos en cada archivo.

La aplicación esta formada por los siguientes 3 ficheros:

* alimento.py. Este archivo define la clase Alimento, que representa un alimento del mundo real. Cualquier alimento está definido por su nombre, con el cual identificamos al alimento de forma única, y por un conjunto de nutrientes que están presentes en dicho alimento. Por tanto, la clase Alimento dispone de un atributo para almacenar el nombre del alimento y un atributo que almacena una lista con los nutrientes o componentes del alimento. Cada componente del alimento se caracteriza por tener un nombre, que lo identifica de forma única, una unidad de representación y un valor. Así pues, un componente se representa en Python en forma de un diccionario con el siguiente formato:

{ nombre: "nombre" , unidad: "unidad", valor: "valor"}

* alimento_scraper.py. Este archivo define la clase AlimentoScraper. Esta clase encapsula la tarea de web scraping de la web de alimentos. Tiene los siguientes atributos:

- url. La url base desde la que se inicia el proceso de parseo. En nuestro caso es fija y es la siguiente:

http://www.bedca.net/bdpub/index.php

- alimentos. Una lista de objetos Alimento donde se van almacenando los alimentos parseados.

- inicio_parseo. Indica el elemento desde el cual se va a empezar a realizar el paseo. Se incluyó como medida para poder reanudar el proceso ante un fallo. Se va actualizando según se va realizando el proceso de parseo, de forma que si se produce un fallo, se puede reanudar el proceso desde el elemento que marque su contenido.

- browser. Instancia del driver para la interacción entre la aplicación y el explorador. 

La clase también dispone de los siguientes métodos:

- start_browser. Crea la instancia del navegador Firefox.

- close_browaser. Cierra el navegador una vez terminado el proceso.

- ir_a_url. Navega hacia la url especificada por parámetro.

- parsea_info_alimento. Esta rutina extrae la información referente a los componentes de un alimento desde la página que describe a dicho alimento. 

- to_csv. Rutina que realiza el volcado de la información recogida durante el proceso de web scraping a un fichero .csv. 

- parseo. Rutina que aglutina los pasos del proceso de parseo.

* main.py. Pequeño script cuya ejecución permite realizar el proceso de parseo de la web.

# 3. Funcionamiento de la aplicación.

En esta sección se explican los pasos necesarios para ejecutar la aplicación y su funcionamiento de una forma más detallada. También se comentan los problemas encontrados y las distintas aproximaciones realizadas para solucionar dichos problemas.

El primer paso para el funcionamiento de la aplicación es importar los elementos definidos en el fichero **alimentos_scraper.py**:

```{r chunk_3_1}
from alimentos_scraper import *
```

Esto nos permite crear un objeto de tipo *AlimentosScraper*. Creamos el objeto *scraper*:

```{r chunk_3_2}
scraper = AlimentosScraper()
```

Con 









