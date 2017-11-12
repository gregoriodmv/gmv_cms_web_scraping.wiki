Una vez generado el fichero **alimentos_raw.csv** mediante la técnica de web scraping, hemos realizado una limpieza en los datos para generar un dataset que se pueda utilizar en cualquier aplicación de *data mining* o *machine learning*

## Carga del dataset
El primer paso en R ha sido la carga del dataset. Al tratarse de un fichero *csv europeo* utilizaremos la función *read.csv2* e indicaremos que queremos usar la coma como separador numérico.

```{r}
options(OutDec= ",")
alimentos <- read.csv2(file.choose(), header = TRUE, encoding = "UTF-8")
```
## Renombrar las columnas
El siguiente paso ha sido renombrar las columnas. Los nombres que venían en la página web eran demasiado largos para ser usados como nombres de columnas. 

```{r}
colnames (alimentos) <- c("Nombre", "Alcohol (g)", "Energía total (kCal)", "Grasa total (g)","Proteina total (g)","Agua (g)", "Fibra total (g)", "Carbohidratos (g)", "A.G docosahexaenóico(g)", "A.G monoinsaturados (g)","A.G poliinsaturados (g)", "A.G saturados.totales.(mg)", "A.G 12.0", "A.G 14.0(mg)", "A.G 16.0(mg)", "A.G 18.0(mg)", "A.G 18.1 n-9 (mg)", "Colesterol(mg)", "A.G 18.2 (mg)", "A.G 18.3 (mg)", "A.G 20.4 n-6", "A.G 20.5", "Vitamina A (mg)", "Vitamina D (mg)", "Vitamina E (mg)", "Folato total(mg)",  "Equivalentes de niacina(mg)", "Riboflavina (mg)",  "Tiamina (mg)", "Vitamina B12 (mg)", "Vitamina B6 (mg)",  "Vitamina C (mg)", "Calcio(mg)",  "Hierro total(mg)", "Potasio(mg)", "Magnesio (mg)", "Sodio(mg)", "Fósforo (mg)", "Ioduro (mg)", "Selenio total (mg)", "Zinc (mg)")
```
Si visualizamos el dataset, esto es lo que vemos:

![](https://github.com/gregoriodmv/gmv_cms_web_scraping/blob/2017_11_09_web_scraping/images/procesamiento/initial_dataset.PNG?raw)

## Procesamiento de la columna Energía Total
La columna Energía Total presentaba varios problemas. En primer lugar, existían valores desconocidos o con un "-" para algunos registros.
Esto se arreglo de la siguiente manera:
```{r}
alimentos$"Energía total (kCal)" <- as.character (alimentos$"Energía total (kCal)")
alimentos$"Energía total (kCal)"[alimentos$"Energía total (kCal)" == ""] <- "?(?)"
alimentos$"Energía total (kCal)"[alimentos$"Energía total (kCal)" == "-"] <- "?(?)"
```
Se substituyo temporalmente los valores desconocidos por "? (?)".

A continuación nos quedamos solo con los valores de las *kCalorias* y descartamos los *kJulios*.   
**Nota:** A partir de las kCalorias es es posible obtener los kJulios.
```{r}
alimentos$"Energía total (kCal)" <- gsub("[\\(\\)]", "", regmatches(alimentos$"Energía total (kCal)", gregexpr("\\(.*?\\)", alimentos$"Energía total (kCal)")))
alimentos$"Energía total (kCal)"[alimentos$"Energía total (kCal)" == "?"] <- "NA"
```
También volvemos a substituir la "?" por NA.

## Remplazamos los valores desconocidos por NA 
A continuación remplazamos todos los valores vacíos, con "-" por NA. También aprovechamos para asignar un valor centinela a la cadena de texto "traza". Traza significa que existe un valor muy pequeño del componente en el alimento. Hemos substituido la cadena "traza" por el valor 0.0000000001.

```{r}
alimentos <- as.data.frame(lapply(alimentos, function(y) gsub("traza", "0.0000000001", y)))
alimentos <- as.data.frame(lapply(alimentos, function(y) gsub("-", "NA", y)))
is.na(alimentos) <- alimentos == "" 
```
## Remplazamos el delimitador numérico por coma 
```{r}
alimentos <- as.data.frame(lapply(alimentos, function(y) as.character(y)))
alimentos <- as.data.frame(lapply(alimentos, function(y) gsub("\\.", "\\,", y)))
```
## Dataset procesado
El resultado del dataset procesado es el siguiente:
![](https://github.com/gregoriodmv/gmv_cms_web_scraping/blob/2017_11_09_web_scraping/images/procesamiento/dataset_processed.PNG?raw)

## Guardamos el dataset 
El último paso, es guardar el dataset procesado en un fichero:
```{r}
write.csv2 (alimentos, "alimentos_procesado.csv")
```