# Bulteka Wody

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/6d82f0b05603b7d7c26ef1eee18874309d68edff/logo.png)

Bienvenida a la wiki de Butelka Wody, un programa que trabaja con archivos .csv de las fuentes de Madrid con una serie de parámetros. Estos archivos se pueden imprimir en pantalla, se puede realizar una serie de operaciones estadísticas y se pueden crear nuevos. En caso de haber datos de pH que hagan que el agua no sea consumible, se notificará en la impresión de la tabla.

## Funciones del programa 
* Lectura de los archivos.
* Pedir nombre del archivo asegurándose de que el nombre del archivo existe.
* Almacenaje de los archivos en estructuras para su posterior trabajo.
* Impresión de archivo en forma de tabla.
* Ordenación correcta de valores en vectores.
  > * Cálculo de la mediana.
* Cálculo de media y valor máximo de un vector.

## Diagrama de flujo

//Poner el diagrama de flujo

## Modo de uso 
Al comenzar el programa, el usuario se encontrará con el siguiente menú de cinco opciones:

![Menú inicial](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Men%C3%BA%20de%20inicio.png)

Si escoge la opción 'a', se le preguntará al usuario el nombre del archivo que pretende imprimir. 

![Pedir nombre archivo](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Pedir%20nombre%20archivo.png)

A continuación, se borra la pantalla y se imprime el nombre de dicho archivo y el propio archivo en forma de tabla. La pantalla queda pausada para que el usuario pueda leer la tabla.

![Imprimir archivo](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Imprimir%20archivo.png)

En cuanto el usuario toca una tecla, es redirigido al menú inicial de nuevo.

Si escoge la opción 'b', se pregunta al usuario el número de tablas que quiere comparar y posteriormente el nombre del fichero o los ficheros.

![Comparar tablas](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Comparar%20tablas.png)

Luego, imprime las opciones estadísticas del programa. Si la opción del usuario había sido dos tablas.

![Comparar dos tablas](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Comparar%20dos%20tablas.png)

Por el contrario, si ha escogido solo una tabla se ofrece las siguientes opciones.
![Comparar una tabla](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Comparar%20una%20tabla.png)

//EXPLICAR CADA ESTADISTICA

Si la opción del menú principal ha sido 'c'. Se pregunta al usuario como pretende llamar a la nueva tabla de fuentes que quiera crear. Pide el año, el mes, el nombre y el número de fuentes que tiene el barrio. Después el programa te pide los datos de cada fuente: el pH, la conductividad, la turbidez y los coliformes. Cuando se termina de introducir la información de una fuente pasa a la siguiente hasta que se terminan de introducir los datos y el programa te imprime la tabla con avisos sobre el pH si no cumple unas condiciones estándar.

![Crear tabla](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Crear%20tabla.png)

Cuando se termina de introducir la información de una fuente pasa a la siguiente hasta que se terminan de introducir los datos y el programa te imprime la tabla con avisos sobre el pH si no cumple unas condiciones estándar.

![Imprimir tabla creada](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Imprimir%20tabla%20creada.png)

## Descripción de la programación

