## Introducción

El programa *MTUOC-corpus-combination.py* es un componente del proyecto MTUOC que tiene como finalidad combinar dos corpus paralelos en uno de solo. La situación típica de uso es el caso de disponer de un corpus paralelo de especialidad de un tamaño insuficiente para entrenar un sistema de traducción automática, pero que existe un corpus paralalelo de tamaño mucho mayor para el mismo par de lenguas que nos puede permitir completar el corpus paralelo de especialidad. El programa selecciona un número determinado de segmentos de corpus de gran tamaño que sean lo más parecidos posible de los del corpus de especialidad. Para seleccionar los segmentos más parecidos el programa calcula un modelo de lengua a partir de los segmentos en la lengua de partida y selecciona los segmentos del corpus de gran tamaño cuya perplejidad de los segmentos en la lengua de partida sean menores.

Este programa también permiten utilizar un corpus monolingüe de especialidad en la lengua de partida y seleccionar los segmentos paralelos más parecidos en un corpus de gran tamaño.

El programa utiliza una base de datos SQLite para almacenar todos los datos por lo que es capaz de trabajar con corpus extraordinariamente grandes, como por ejemplo el CCMatrix, con más de 400 millones de segmentos para algunos pares de lenguas. Hay que tener en cuenta, no obstante, que cuanto mayor sea el corpus general más tiempo tardará el proceso de combincación de corpus y más espacio en el disco duro se necesitará.

## Obtención e instalación

El programa se puede obtener de [Github](https://github.com/aoliverg/MTUOC-corpus-combination). Se puede obtener el programa haciendo:

```https://github.com/aoliverg/MTUOC-corpus-combination.git```

El programa no requiere ninguna instalación, pero necesita tener disponibles los scripts y programas auxiliares del proyecto MTUOC, que se pueden obtener de [Github](https://github.com/aoliverg/MTUOC). Para obtenerlo puedes hacer:

```git clone https://github.com/aoliverg/MTUOC.git```

También será necesario instalar algunas dependencias de los programas. Se puede hacer utilizando el archivo requirements.txt:

```sudo pip3 install -r requirements.txt```

Y una vez clonado conviene poner todo el directorio en la raíz del sistema (puede ponerse en cualquier otro directorio, pero supondrá modificar algunos archivos de configuración).

```sudo mv MTUOC/ /MTUOC```

Una vez hecho esto hay que dar permisos de ejecución a algunos scripts:

```
sudo chmod +x /MTUOC/atools
sudo chmod +x /MTUOC/build_binary
sudo chmod +x /MTUOC/eflomal-align.py
sudo chmod +x /MTUOC/fast_align
sudo chmod +x /MTUOC/lmplz
```


Además, será necesario instalar algunas dependencias del programa MTUOC-corpus-combination. Para ello se puede utilizar el archivo requirements.txt de la siguiente manera:

```sudo pip3 install -r requirements.txt```

## Uso

Para utilizar el programa primero es necesario editar el archivo de configuración *config-corpus-combination.yaml*. Los archivos *yaml* son archivos de texto que se pueden editar en cualquier editor de textos.

```
[ 1] MTUOC: /MTUOC

[ 2] corpusSPE: corpusSPE-eng-spa.txt
[ 3] corpusGEN: corpusGEN-eng-spa.txt.gz
[ 4] corpusSELECTED: corpusSELECTED-eng-spa.txt
[ 5] corpus_GEN_SEL_LINES: 10000000
[ 6] corpus_GEN_MAX_READ: -1
[ 7] from_scores_database: False
[ 8] scores_database_name: CCMatrix-Sherlock-Holmes-eng-spa.sqlite
[ 9] valsize: 5000
[10] evalsize: 5000
[11] SLcode3: eng
[12] SLcode2: en
[13] TLcode3: spa
[14] TLcode2: es

[15] tokenize_for_language_model_creation: True
[16] SL_TOKENIZER: MTUOC_tokenizer_eng
[17] TL_TOKENIZER: MTUOC_tokenizer_spa

[18] VERBOSE: True
[19] LOG_FILE: combination_log.txt
```

En [1] indicamos el directorio donde tenemos los componentes del proyecto MTUOC. Si los has puesto en la raíz, lo puedes dejar como está.
En [2] indicamos el corpus de especialidad (el de menor tamaño). Puede ser tanto un corpus paralelo, como uno monolingüe.
En [3] indicamos el corpus general (el de gran tamaño). Este necesariamente tiene que ser un corpus paralelo. El corpus puede estar comprimido en gzip.
En [4] indicamos el nombre que queremos que tenga el corpus resultante.
En [5] indicamos el número de segmentos paralelos que queremos seleccionar.
En [6] indicamos el número máximo de líneas que queremos leer del corpus general. El -1 por defecto indica que queremos leer todo el corpus general.
En [7] *from_scores_database*, si lo ponemos en True significa que ya tenemos calculada la base de datos de *scores* (perplejidades) y que no es necesario calcularla de nuevo. Esto es útil si para los mismos corpus queremos seleccionar fragmentos de diferentes tamaño. La primera vez pondremos *from_scores_database* en False, de manera que se cacularán los *scores* y las siguientes veces lo pondremos en True para ahorrarnos el cálculo de los *scores*.
En [8] indicamos el nombre que queremos que tenga la base de datos de *scores*.
En [9] y [10] indicamos el número de segmentos de los fragmentos de validación y evaluación.
De [11] a [14] indicamos los códigos de lengua de 2 y 3 letras para la lengua de partida y la de llegada.
En [15] indicamos si queremos tokenizar el corpus para el cálculo del modelo de lengua.
En [16] y [17] indicamos los tokenizadores para las lenguas de partida y de llegada.
En [18] indicamos si deseamos obtenre información por pantalla sobre la evolución del proceso.
En [19] indicamos el nombre del archivo de log.

Una vez configurados todos los parámetros, podemos ejecutar el programa haciendo:

```python3 MTUOC-corpus-combination.py```

## Ejemplos de uso

Puedes descargar unos archivos para probar el programa de este [enlace](http://lpg.uoc.edu/XXX). Descomprime el archivo y entra en el directorio que se ha creado. Verás dos subdirectorios:

* pc-pc: ejemplo de selección a partir de un corpus paralelo.
* mc-pc: ejemplo de selección a partir de un corpus monolingüe.

### pc-pc

