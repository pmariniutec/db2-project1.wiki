# Resultados

## Aplicación
Como resultado final se obtuvo una aplicación capaz de manejar datos desde disco utilizando ISAM y B+ Tree como estrategias de organización de archivos.

Se creo una aplicación con interfaz gráfica para poder visualizar y manipular los datos con una interfaz amigable para el usuario a través de las técnicas de organización de archivos mencionadas previamente.

![GUI Application](./gui.png)
![GUI Application Add](./gui_add.png)

## Comparaciones
Los resultados fueron como los descritos en la sección de resultados esperados. ISAM tiene mejores resultados, sin embargo se sabe que para una tabla con datos no estáticos como los que se utilizaron en el proyecto, la estructura B+ Tree debería tener mejores resultados.
![cuadro comparativo de isam](./isamframe.png)
![grafica de cuadro isam](./isamgraf.png)
![cuadro comparativo de btree](./btreeframe.png)
![grafica de cuadro btree](./btreegraf.png)



# Conclusiones

Se creó una aplicación capaz de aplicar estrategias de orgnización de archivos mediante una interfaz polimórfica. Esto permite agregar y modificar fácilmente las estrategias usadas, sin tener que alterar el código que utiliza estas estrategias. La aplicación cuenta con una interfaz gráfica que permite, con mayor facilidad, utilizar las funcionalidades de las estrategias de organización de archivos.

La mayor dificultad se presento en poder implementar las estrategias de organización en memoria secundaria, puesto que es un concepto no tan trabajado anteriormente y existen algunos cambios en la lógica que debe trabajarse para que funcione correctamente. Las pruebas se ejecutaron satisfactoriamente y se pudieron comparar los tiempos de ejecución de ambas estrategias.
