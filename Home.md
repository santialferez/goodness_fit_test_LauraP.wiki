# Explicación de las diferentes pruebas de normalidad (goodnes of fit test)

### Preparación de los datos
Tomaré como ejemplo inicial, el descriptor _NC_ratio_ para "todas" las identidades. El archivo del conjunto de datos utilizados es: _12960CellImages_WithOutliers_140Sel_LauraP_paper.mat_ (también podría ser .xls). 
Si se realiza una gráfica del histograma de este descriptor, haciendo una superposición con lo que debería ser una distribución (densidad) normal, resulta en:

 ![Histogram of the NC_ratio](https://github.com/santialferez/goodness_fit_test_LauraP/blob/master/Docs/%20NCratio_histogram.png?raw=true)

En esta figura claramente se ve que no la distribución no tiene forma Gaussiana.

## Pruebas de normalidad

### One-sample Kolmogorov-Smirnov test

Consiste en una prueba de decisión, para la hipótesis nula de que los datos provienen de una **distribución normal estandarizada**. 

