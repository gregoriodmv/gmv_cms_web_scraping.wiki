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

Al crear el objeto, estamos indicando de forma implícita que la url sobre la que se va a realizar el proceso de web scraping es http://www.bedca.net/bdpub/index.php. También se inicializa la lista de alimento a una lista vacía y se indica que el proceso de parseo se inicie en el elemento 2 (Esto se explicará más adelante).

Para iniciar el proceso de parseo, simplemente invocamos la rutina *parseo* del objeto *scraper*:

```{r chunk_3_3}
ret = scraper.parseo()
```

La rutina devuelve *True* si el proceso de parseo ha terminado correctamenteo o *False* en otro caso. Se asigna el retorno de la rutina a la variable **ret** para determinar que hacer en caso del resultado del proceso.

El proceso de parseo se inicia con la creación de una instancia del navegador con el que Python va a interactuar para navegar a través de la página. De esto se encarga la rutina *start_browser* de la clase AlimentosScraper:

```{r chunk_3_4}
self.start_browser()
```
Una vez que tenemos la instancia creada, le indicamos que navegue hasta la página desde la que se inicia el proceso de parseo: http://www.bedca.net/bdpub/index.php

La página tiene el siguiente aspecto:

![Página inicial](../images/aplicacion/index.png)

[[gregoriodmv/gmv_cms_web_scraping/images/aplicacion/index.png]]

En contenido de la página es renderizado de forma dinámica utilizando Javascript. Es por ello que necesitamos que la aplicación interactúe con un navegador para poder movernos por los distintas secciones de la página. 

Desde este punto, necesitamos que el navegador haga click en el botón "Consulta", sitado en la esquina superior derecha de la pantalla:

![Detalle del botón "Consulta"](/images/aplicacion/boton_consulta.png?raw=true)

Esto se realiza a través del siguiente fragmento de código:

```{r chunk_3_5}
        button = self.browser.find_element_by_css_selector('div.link:nth-child(4) > a:nth-child(1)')
        if not button:
            print "El boton 'Consulta' no existe. Se cancela el proceso"
            return False

        button.click()
```

Cada elemento html representado en la página tiene una serie de códigos que permiten su identificación. Uno de ellos es el selector CSS. Utilizando las herramientas de desarrolador proporcionadas por los navegadores actuales podemos obtener de forma sencilla estos identificadores. En nuestro caso el selector CSS:

![Como obtener el selector CSS desde el inspector de Firefox](/images/aplicacion/selector_css.png?raw=true)

Una vez que sabemos como identicar el botón, usamos la rutina *find_element_by_css_selector* del driver de Firefox para que busque el botón y nos lo devuelva en la variable *button*. Si el botón se ha podido obtener, se simula el click sobre el usando la rutina *click()*.

Al pinchar sobre "Consulta" se accede a la siguiente página:

![Ventana "Consulta"](/images/aplicacion/ventana_consulta.png?raw=true)

En este caso nos interesa acceder a la lista alfabética de alimentos, por lo que realizamos click sobre el botón "Lista alfabética":

![Detalle del botón "Lista alfabética"](/images/aplicacion/boton_lista.png?raw=true)

El proceso es exáctamente el mismo que se realizó para seleccionar y hacer click en el botón "Consulta", pero usando el selector ccs propio del botón "Lista alfabética".

Al hacer click sobre el botón accedemos a la siguiente página:

![Ventana listado alimentos](/images/aplicacion/ventana_listado_alimentos.png?raw=true)

Por defecto esta página muestra una lista ordenada de los alimentos cuyo nombre comienza por la letra "A". Una posible aproximación sería obtener todos los alimentos que comienzan por "A", a continuación obtener todos los alimentos que comienzan por "B" y así consecutivamente. Sin embargo, la página nos proporciona la opción de visualizar todos los alimentos en una misma tabla a través del botón "Todos":

![Detalle del botón "Todos"](/images/aplicacion/boton_todos.png?raw=true)

Por tanto, se hace click sobre el botón "Todos". De nuevo, el proceso es exáctamente el mismo que para los botones anteriores, cambiando simplemente el selector css empleado para identificar el botón "Todos".

Al pinchar en el botón aparece una tabla que contiene todos los alimentos de la base de datos de la página. Cada fila de la tabla se corresponde con un alimento. Los valores de "Id", "Nombre" y "Name" de cada alimentos son elementos "clickables" que nos llevan a la página que describe el alimento. El proceso de parseo se ha implementado de la siguiente forma: Se recorre la tabla y para cada fila, se obtiene el valor del campo "Nombre" a través de su identificador xpath (otro identificador de un elemento dentro de una página html). De esta forma extraemos el nombre del alimento y el link que nos permite acceder a la página con la descripción del alimento. Utilizando las herramientas de desarrollador de Firefox, determinamos que el xpath del elemento que representa el valor de "Nombre" para cada fila de la tabla tiene el siguiente formato:

**/html/body/div[1]/div/div[3]/div[2]/div[2]/table/tbody/tr[*num_fila*]/td[2]/a**

donde num_fila es el número de fila de la tabla a la que se corresponde dicho elemento. Inspeccionando la tabla, comprobamos que el primer alimento está en la fila 2 de la tabla y el último está en la fila 950 (Por ello el atributo *inicio_parseo* se inicializa a 2 al crear el objeto AlimentosScraper).

El siguiente fragmento de código 
















