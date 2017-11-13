El dataset inicial que hemos generado lo hemos guardado en el fichero: *alimentos_raw.csv*. 
Posteriormente, hemos generado otro dataset más procesado al que hemos llamado *alimentos_procesado.csv*.

El número de registros que hemos conseguido extraer son 949 y el número de campos son 41 en el caso de *alimentos_raw.csv* y de 42 en el caso de *alimentos_procesado.csv*, ya que incluye una columna con el índice. 

Los campos que encontramos en los datasets generados son los siguientes:

* Nombre del alimento
* Campos sobre *carbohidratos*: fibra o carbohidratos
* Campos sobre *grasas*: datos sobre los distintos ácidos grasos
* Campos sobre *vitaminas*: A, D, E,...
* Campos sobre minerales: hierro, calcio, ...
* Campos proximales: alcohol, energía total, grasa total, proteína total y agua

* La mayoría de los campos son valores continuos que representan valores de masa (en g, mg o ug). El único campo que no es una mas es el de energía total.
* El campo de energía está expresado en kJ o kCal. En el fichero *alimentos_raw.csv* contiene los dos valores en el formato "kJ (kCal)". En el fichero *alimentos_procesado.csv*, sólo se indica el valor en kCal, ya que es posible obtener los kJulios a partir de ésta. 
* Algunos micronutrientes cuyo porcentaje de la masa en el alimento es ínfimo se representan mediante la etiqueta "traza" en lugar de un valor numérico. En el fichero *alimentos_raw* se conserva la etiqueta "traza", en el fichero *alimentos_procesado* lo hemos substituido por un valor muy pequeño.
* Por último, indicar que en las columnas de cada atributo, indicamos la unidad entre paréntesis.