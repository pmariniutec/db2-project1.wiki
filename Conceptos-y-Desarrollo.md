Para el desarrollo del proyecto se utilizó el lenguaje de programación C++ y la librería [Qt](https://www.qt.io/) para la creación de interfaces. Las técnicas de organización que se implementaron fueron Indexed Sequential Access Method (ISAM) y Extendible Hashing, a continuación se explicarán los conceptos de estas y como fueron desarrolladas.

# Ténicas 
## Indexed Sequential Access Method (ISAM)
ISAM es una técnica de organización de archivos creada por IBM con la intención de disminuir el tiempo de acceso a la data. La data es manejada en forma de records de tamaño fijo y usualmente es mantenida de manera desordenada o parcialmente ordenada dentro de los archivos. Esta técnica está basada en la utilización de indices, los cuales almacenan punteros a los diferentes records existentes y pueden ser implementados de multiples formas, sin embargo en todos los casos se debe mantener ordenado con respecto a un campo elegido de la data. La caracteristica principal de ISAM es que mantiene un indice de un tamaño lo suficientemente pequeño como para poder ser utilizado en la memoria principal y realizar operaciones mucho más efectivas.

La implementación que se dió en este proyecto fue la de un ISAM con indice denso. Los indices densos tienen la particularidad de mantener una tupla de [key, dirección] por cada record de la data, de esta forma se puede acceder directamente a cualquier registro desde el indice. Esta implementación es bastante rápida, ya que las busquedas se realizan mediante un binary search. Sin embargo la cantidad de espacio que ocupa el indice en la memoria principal es bastante grande comparado con las demás implementaciones como en los casos de sparse y multilevel index.
## Extendible Hashing
# Resultados
