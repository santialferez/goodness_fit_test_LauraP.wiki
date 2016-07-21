**Condiciones para ANOVA y prueba de similitud**

Para realizar un one-way ANOVA, se debe comprobar que se cumple las condiciones de normalidad y homogeneidad de varianzas. Es decir, que si alguna de estas condiciones no se cumplen, se debe en lo posible aplicar técnicas paramétricas.

La prueba general de Kruskal-Wallis muestra un valor p cero, rechazando la hipótesis nula de que todas las distribuciones correspondientes a los grupos celulares provengan de la misma distribución. 

## Multiple comparación con la aproximación dunn-sidak

El resultado en Matlab produce una tabla:

     Group1         Group2           Low      MeanRanks      Up           p     
    ________    _______________    _______    _________    _______    __________

    'CLR'       'HCL'              -315.07     300.53       916.13       0.99791
    'CLR'       'LCM'              -7495.2    -7010.9      -6526.6             0
    'CLR'       'LF'                -10152    -9637.6      -9122.8             0
    'CLR'       'LLC'              -6986.7    -6550.7      -6114.7             0
    'CLR'       'LLGG_T'           -1563.2      -1016      -468.69    4.3926e-08
    'CLR'       'LZME'             -1287.4    -725.99      -164.56     0.0010252
    'CLR'       'NORMAL'           -5118.2    -4599.2      -4080.3             0
    'CLR'       'SEZARY'           -5585.7    -5010.5      -4435.4             0
    'CLR'       'BLAST'            -6907.7    -6432.1      -5956.5             0
    'CLR'       'PROLYMPHOCYTE'    -4011.1    -3482.2      -2953.2             0
    'HCL'       'LCM'              -7909.5    -7311.4      -6713.3             0
    'HCL'       'LF'                -10561    -9938.1      -9315.1             0
    'HCL'       'LLC'              -7410.9    -6851.2      -6291.6             0
    'HCL'       'LLGG_T'           -1966.6    -1316.5       -666.4    1.1189e-09
    'HCL'       'LZME'             -1688.6    -1026.5      -364.46    1.5724e-05
    'HCL'       'NORMAL'           -5526.2    -4899.8      -4273.3             0
    'HCL'       'SEZARY'           -5984.8    -5311.1      -4637.3             0
    'HCL'       'BLAST'            -7323.6    -6732.6      -6141.6             0
    'HCL'       'PROLYMPHOCYTE'    -4417.4    -3782.7      -3147.9             0
    'LCM'       'LF'               -3120.4    -2626.7        -2133             0
    'LCM'       'LLC'               49.335     460.21       871.08      0.011438
    'LCM'       'LLGG_T'            5467.5     5994.9       6522.4             0
    'LCM'       'LZME'              5742.7     6284.9       6827.1             0
    'LCM'       'NORMAL'            1913.6     2411.7       2909.7             0
    'LCM'       'SEZARY'              1444     2000.3       2556.7             0
    'LCM'       'BLAST'             126.11      578.8       1031.5     0.0012706
    'LCM'       'PROLYMPHOCYTE'     3020.3     3528.7       4037.2             0
    'LF'        'LLC'               2640.6     3086.9       3533.2             0
    'LF'        'LLGG_T'            8066.1     8621.6       9177.2             0
    'LF'        'LZME'              8342.1     8911.6       9481.1             0
    'LF'        'NORMAL'            4510.7     5038.4         5566             0
    'LF'        'SEZARY'              4044       4627       5210.1             0
    'LF'        'BLAST'             2720.4     3205.5       3690.6             0
    'LF'        'PROLYMPHOCYTE'     5617.9     6155.4         6693             0
    'LLC'       'LLGG_T'            5051.3     5534.7       6018.2             0
    'LLC'       'LZME'              5325.3     5824.7       6324.1             0
    'LLC'       'NORMAL'            1500.3     1951.5       2402.6             0
    'LLC'       'SEZARY'            1025.3     1540.1         2055             0
    'LLC'       'BLAST'            -281.92      118.6       519.11             1
    'LLC'       'PROLYMPHOCYTE'     2605.9     3068.5       3531.1             0
    'LLGG_T'    'LZME'             -309.08     289.96          889       0.99826
    'LLGG_T'    'NORMAL'           -4142.7    -3583.3      -3023.9             0
    'LLGG_T'    'SEZARY'           -4606.5    -3994.6      -3382.7             0
    'LLGG_T'    'BLAST'            -5935.6    -5416.1      -4896.7             0
    'LLGG_T'    'PROLYMPHOCYTE'    -3034.9    -2466.2      -1897.5             0
    'LZME'      'NORMAL'           -4446.5    -3873.2        -3300             0
    'LZME'      'SEZARY'           -4909.2    -4284.6      -3659.9             0
    'LZME'      'BLAST'            -6240.5    -5706.1      -5171.7             0
    'LZME'      'PROLYMPHOCYTE'    -3338.5    -2756.2      -2173.8             0
    'NORMAL'    'SEZARY'           -998.06    -411.32       175.41       0.67646
    'NORMAL'    'BLAST'            -2322.4    -1832.9      -1343.4             0
    'NORMAL'    'PROLYMPHOCYTE'     575.55     1117.1       1658.6     4.717e-10
    'SEZARY'    'BLAST'            -1970.3    -1421.5      -872.78             0
    'SEZARY'    'PROLYMPHOCYTE'     932.77     1528.4         2124             0
    'BLAST'     'PROLYMPHOCYTE'     2449.8     2949.9       3450.1             0


Donde también se muestra la siguiente tabla comparativa de las medias de los rangos:

![means_ranks_dunnsidak](https://cloud.githubusercontent.com/assets/19431593/17008432/7fee5640-4ef1-11e6-9ba4-167735a335f8.png)

