# Procesamiento del dataset con R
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


