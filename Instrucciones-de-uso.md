# Introducción

El programa *MTUOC-corpus-combination.py* es un componente del proyecto MTUOC que tiene como finalidad combinar dos corpus paralelos en uno de solo. La situación típica de uso es el caso de disponer de un corpus paralelo de especialidad de un tamaño insuficiente para entrenar un sistema de traducción automática, pero que existe un corpus paralalelo de tamaño mucho mayor para el mismo par de lenguas que nos puede permitir completar el corpus paralelo de especialidad. El programa selecciona un número determinado de segmentos de corpus de gran tamaño que sean lo más parecidos posible de los del corpus de especialidad. Para seleccionar los segmentos más parecidos el programa calcula un modelo de lengua a partir de los segmentos en la lengua de partida y selecciona los segmentos del corpus de gran tamaño cuya perplejidad de los segmentos en la lengua de partida sean menores.

Este programa también permiten utilizar un corpus monolingüe de especialidad en la lengua de partida y seleccionar los segmentos paralelos más parecidos en un corpus de gran tamaño.

# Obtención e instalación

El programa se puede obtener de [Github](https://github.com/aoliverg/MTUOC-corpus-combination). Se puede obtener el programa haciendo:

```https://github.com/aoliverg/MTUOC-corpus-combination.git```

El programa no requiere ninguna instalación, pero necesita tener disponibles los scripts y programas auxiliares del proyecto MTUOC, que se pueden obtener de [Github](https://github.com/aoliverg/MTUOC). Para obtenerlo puedes hacer:

```git clone https://github.com/aoliverg/MTUOC.git```

También será necesario instalar algunas dependencias de los programas. Se puede hacer utilizando el archivo requirements.txt:

```sudo pip3 install -r requirements.txt```

Y una vez clonado conviene poner todo el directorio en la raíz del sistema (puede ponerse en cualquier otro directorio, pero supondrá modificar algunos archivos de configuración).

```sudo mv MTUOC/ /MTUOC```



Además, será necesario instalar algunas dependencias del programa MTUOC-corpus-combination. Para ello se puede utilizar el archivo requirements.txt de la siguiente manera:

```sudo pip3 install -r requirements.txt```



