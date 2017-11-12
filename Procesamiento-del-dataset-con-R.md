# Procesamiento del dataset con R
Una vez generado el fichero **alimentos_raw.csv** mediante la técnica de web scraping, hemos realizado una limpieza en los datos para generar un dataset que se pueda utilizar en cualquier aplicación de *data mining* o *machine learning*

## Carga del dataset
El primer paso en R ha sido la carga del dataset. Al tratarse de un fichero *csv europeo* utilizaremos la función *read.csv2* e indicaremos que queremos usar la coma como separador numérico.

```{r}
options(OutDec= ",")
alimentos <- read.csv2(file.choose(), header = TRUE, encoding = "UTF-8")
```