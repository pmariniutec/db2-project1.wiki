Para el desarrollo del proyecto se utilizó el lenguaje de programación C++ y la librería [Qt](https://www.qt.io/) para la creación de interfaces. Las técnicas de organización que se implementaron fueron Indexed Sequential Access Method (ISAM) y Extendible Hashing, a continuación se explicarán los conceptos de estas y como fueron desarrolladas.

# Ténicas aplicadas
## Indexed Sequential Access Method (ISAM)
ISAM es una técnica de organización de archivos creada por IBM con la intención de disminuir el tiempo de acceso a la data. La data es manejada en forma de records de tamaño fijo y usualmente es mantenida de manera desordenada o parcialmente ordenada dentro de los archivos. Esta técnica está basada en la utilización de indices, los cuales almacenan punteros a los diferentes records existentes y pueden ser implementados de multiples formas, sin embargo en todos los casos se deben mantener ordenados con respecto a un campo elegido de la data. La caracteristica principal de ISAM es que mantiene un indice de un tamaño lo suficientemente pequeño como para poder ser utilizado en la memoria principal y realizar operaciones mucho más efectivas.

La implementación que se dió en este proyecto fue la de un ISAM con indice denso. Los indices densos tienen la particularidad de mantener una tupla de `[key, dirección]` por cada record de la data, de esta forma se puede acceder directamente a cualquier registro desde el indice. Esta manera de implementar permite un acceso bastante rápido, ya que las busquedas se realizan mediante un binary search. Sin embargo la cantidad de espacio que ocupa el indice en la memoria principal es bastante grande comparado con las demás implementaciones como en los casos de sparse y multilevel index.
### Funciones principales
### Insert
Para la inserción de datos primero se debe realizar una busqueda en el indice del key perteneciente al record que se quiere añadir. Si no se encuentra lo único que es necesario hacer es agregar el registro al final del archivo de datos y agregar un nuevo elemento al indice que contenga como valor la última posición del archivo de datos y la key del record. En caso contrario, si se encuentra dentro del indice se tendrá que cambiar el valor en la tupla identificada y igualmente añadir el elemento al final del archivo de datos.

Para manejar los objetos repetidos entre los datos se puede utilizar una variable global que vaya contando la cantidad de registros duplicados, de esta manera al momento de insertar una tupla en el indice solo se le deberá sumar la cantidad guardada en la variable a la cantidad de elementos en el archivo de datos como en `	index_record->second = m_index.size() + REPEATED;`. 

### Delete
La funcionalidad de remover registros en ISAM se basa en desenlazar el record del indice. Primero se realiza una busqueda dentro del indice, luego se cambia el valor de la dirección por un valor negativo, lo cual indica que no debe ser tomado en cuenta al momento de reescribir los datos, ya sea por compresión o por dejar de utilizarlo.

### Search
La busqueda de records es bastante simplificada en ISAM debido al uso del indice. Primero se realiza una busqueda binaria en la estructura del indice, en el contexto de este proyecto vendría a ser un map. Si se encuentra la key del record en el indice tan solo habría que leer el valor que almacena la tupla identificada e ir directamente a esa posición dentro del archivo de datos para leer el registro que se requiere. En caso no se encuentre el elemento dentro del indice la función debería retornar una exepción como `throw std::invalid_argument( "Key value is not found" );`.

## Extendible Hashing
Se basa en 2 conceptos principales:
- Directorios: Almacenan las direcciones/posiciones de los buckets. Se asigna un ID único a cada directorio.

- Buckets: Almacenan la data

El sistema trata a cada hash como un string de bits. Existe un "Global depth" que denota el numero de bits que son usados por la función de Hashing para categorizar los keys. El "Local Depth" es similar al global depth, pero es asociado a cada bucket en vez de al directorio. La mayor ventaja que tiene este método es que no necesita manejar páginas de overflow (a diferencia del hashing lineal), ya que este método puede duplicar el tamaño del directorio, lo cual duplica la cantidad de buckets.

Para la implementación, se utilizaron 2 estructuras principales.
```
struct IndexInfo {
  std::string m_fullName;
  std::string m_name;
  int m_localDepth;
}
struct Bucket {
  int next;
  int size;
  char* key[BUCKET_SIZE];
  long pos[BUCKET_SIZE];
};
```
IndexInfo para manipular y generar la representación de los indices en binario y una estructura de Bucket para almacenar los keys.Se implementaron las funciones de lectura / escritura en disco utilizando la librería estándar de C++ `fstream`. Para la inserción, se implementaron las funcionalidades de "splitting" y "merge" de los buckets en caso fuese necesario. Cada Bucket se crea como un archivo en disco por separado y se mantiene un índice en ram (que es guardado en disco cuando la aplicación termina) utilizando un `std::map` para poder localizar las ubicaciones y nombres de cada índice en O(1).

# Simulación de transacciones
Para simular las transacciones se utilizó `std::thread` para lanzar procesos de lectura y escritura (a través de alguna estrategia de organización de archivos) en paralelo. Utilizando un `std::mutex` se pudo realizar un lock en los archivos que estaban siendo escritos o leídos para luego ser escritos.

# Resultados

Como resultado final se obtuvo una aplicación capaz de manejar datos desde disco utilizando ISAM y Extendible Hashing como estrategias de organización de archivos.

Se creo una aplicación con interfaz gráfica para poder visualizar y manipular los datos con una interfaz amigable para el usuario a través de las técnicas de organización de archivos mencionadas previamente.

![GUI Application](./gui.png)
![GUI Application Add](./gui_add.png)


# Conclusiones

Se creó una aplicación capaz de aplicar estrategias de orgnización de archivos mediante una interfaz polimórfica. Esto permite agregar y modificar fácilmente las estrategias usadas, sin tener que alterar el código que utiliza estas estrategias. La aplicación cuenta con una interfaz gráfica que permite, con mayor facilidad, utilizar las funcionalidades de las estrategias de organización de archivos.

La mayor dificultad se presento en poder implementar las estrategias de organización en memoria secundaria, puesto que es un concepto no tan trabajado anteriormente y existen algunos cambios en la lógica que debe trabajarse para que funcione correctamente. Las pruebas se ejecutaron satisfactoriamente y se pudieron comparar los tiempos de ejecución de ambas estrategias.
