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

## Modo de uso 
Al comenzar el programa, el usuario se encontrará con el siguiente menú de cinco opciones:

![Menú inicial](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Men%C3%BA%20de%20inicio.png)

### Opción 'a'. Imprimir archivo

Si escoge la opción 'a', se le preguntará al usuario el nombre del archivo que pretende imprimir. Con avisos si el pH no cumple con unas condiciones. 

![Pedir nombre archivo](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Pedir%20nombre%20archivo.png)

A continuación, se borra la pantalla y se imprime el nombre de dicho archivo y el propio archivo en forma de tabla. La pantalla queda pausada para que el usuario pueda leer la tabla. Con avisos si el pH no cumple con unas determinada condiciones. 

![Imprimir tabla creada](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Imprimir%20tabla.png)

En cuanto el usuario toca una tecla, es redirigido al menú inicial de nuevo.

### Opción 'b'. Comparar una o más tablas

Si escoge la opción 'b', se pregunta al usuario el número de tablas que quiere comparar y posteriormente el nombre del fichero o los ficheros.

![Comparar tablas](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Comparar%20tablas.png)

Luego, imprime las opciones estadísticas del programa. Si la opción del usuario había sido dos tablas.

![Comparar dos tablas](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Comparar%20dos%20tablas.png)

Por el contrario, si ha escogido solo una tabla se ofrece las siguientes opciones.

![Comparar una tabla](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Comparar%20una%20tabla.png)

Tras escoger alguna de las opciones, se preguntará a cuál de los datos almacenados se quiere realizar lo pedido anteriormente (media, mediana, valor máximo, etc.).

![Menú estadísticas entero](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Men%C3%BA%20estad%C3%ADsticas%20entero.png)

 A continuación, se borrará la pantalla y se imprimirá lo pedido como se observa en la siguiente imagen.

![Media pH](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Media%20pH.png)

### Opción 'c'. Crear una nueva tabla

Si la opción del menú principal ha sido 'c'. Se pregunta al usuario como pretende llamar a la nueva tabla de fuentes que quiera crear. Pide el año, el mes, el nombre y el número de fuentes que tiene el barrio. Después el programa te pide los datos de cada fuente: el pH, la conductividad, la turbidez y los coliformes. Cuando se termina de introducir la información de una fuente pasa a la siguiente hasta que se terminan de introducir los datos y el programa te imprime la tabla con avisos sobre el pH si no cumple unas condiciones estándar.

![Crear tabla](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Crear%20tabla.png)

Cuando se termina de introducir la información de una fuente pasa a la siguiente hasta que se terminan de introducir los datos y el programa te imprime la tabla.

### Opción 'd'. Instrucciones

En caso de elegir la opción 'd' del menú principal, se imprimirá un pequeño menú de instrucciones. Las opciones 'a' y 'b' de este menú imprimirán en pantalla lo pedido. Si el usuario escoge la opción 'c', se volverá al menú de inicio.

![Instrucciones impresas](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Instrucciones%20impresas.png)

### Opción 'e'. Salir

Si el usuario escoge la opción 'e', se borrará la pantalla y se imprime en pantalla '¡Nos vemos!'. En cuanto el usuario presione cualquier tecla, el programa se cierra.

![Salir](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Salir.png)

## Diagrama de flujo

![BUTELKA WODY](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/BUTELKA%20WODY.png)

## Descripción de la programación

### Función menú
Entrando al programa, se utiliza una función para imprimir el logotipo de la marca junto con un menú de inicio, se pide al usuario elegir entre cinco posibles opciones. El menú está metido en un bucle que repite la pregunta si la opción escogida no es una de la ofertadas. La elección se devuelve a la función main, en la que se trata la información con un switch-case.

![Menú inicio progra](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/Men%C3%BA%20inicio%20progra.png)

### Función nomcsv

En primer lugar, el programa te da la opción de poder ver el fichero ya previamente creado, para ello se le pedirá al usuario el año, mes y barrio. En el año y mes se mete una función contador 'nChar', para asegurar que el nombre es correcto. El lugar debe estar iniciado por una letra mayúscula por el mismo motivo. Al devolver el nombre del csv a la main, si el fichero no existe, saltará un aviso de que no se ha podido abrir y llevará al usuario al menú principal de nuevo. Si todo está bien introducido, el programa continuará funcionando. 

![Comprobar que el archivo existe](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/comprobar%20archivo%20existe.png)

Además de eso, el programa a la hora de leer el fichero e imprimirlo detectará si tiene un pH muy bajo o muy alto (a partir de la media de ese parámetro que habrá sido previamente almacenada en un vector), para que salte un aviso en esos casos como consejo para solucionar dicho problema en el barrio.

Cuando escoges la opción de elegir cuantas tablas deseas comparar, si la opción elegida es ‘1’, el programa ejecutará una serie de estructuras, en donde se pedirá el nombre del fichero creado (es decir, el año, mes y barrio). 

Una vez introducidos estos datos, se abrirá el fichero, y volverá a ejecutarse una nueva estructura de menú, en la que aparecerán distintas opciones a elegir (media, mediana, máximo valor, entre otras…). El switch case intervendrá aquí para que se lleven a cabo cualquiera de las opciones.

Si la opción a consultar es la ‘a’, se realizará la media a partir de la estructura creada, y nuevamente se volverá a abrir un nuevo menú para consultar la media de los diferentes parámetros. Si se desea saber otra media, el programa le llevará nuevamente al inicio para volver a consultar así otras estadísticas.

Si la elección ha sido ‘b’ o ‘c’ tendrá la misma estructura que ‘a’, es decir, se desempeñará la estructura de o bien calcular el valor máximo o la mediana, para después proceder a abrirse un nuevo menú para saber el valor del parámetro deseado.

Si resulta ser la ‘d’ o la ‘e’, el programa ordenará el vector del parámetro preferido según desee el usuario (de mayor a menor o de menor a mayor). Para ello el programa vuelve a recurrir a una estructura (que ordena los parámetros según el orden que ha sido seleccionado), donde el switch case intervendrá para que se imprima una cosa u otra según la decisión del usuario.

Si en lugar de pedir las estadísticas con una sola tabla, se selecciona la opción de que las compare con un segundo archivo, el programa te pedirá el nombre de los dos ficheros, abriéndose así ambos en modo lectura para poder trabajar con sus vectores correspondientes .
Una vez introducidos correctamente, se generará un nuevo menú a partir de una estructura donde el navegante podrá deliberar desde la media, el máximo valor y la mediana de cada parámetro de cada archivo individualmente (esto funciona exactamente igual que la opción ‘1’ explicada anteriormente), hasta la media y el máximo valor de los dos ficheros. En esta última opción compara las dos estadísticas calculadas anteriormente y almacenadas como vector, y determina cuál de las dos constan de un valor superior.

Al volver al inicio del programa, también existe una opción para crear el fichero (‘c’) en caso de no haber sido éste creado previamente. Donde se pedirán las mismas condiciones que en la opción ‘a’ para crear el nombre del documento. Además se pedirán el número de fuentes a añadir para ese barrio y se generará un bucle a partir de este dato para poder así completar los valores de cada parámetro por fuente. Por último, se imprimirá el fichero creado para comprobar los valores introducidos por el usuario.

Finalmente, la cuarta opción del inicio (‘d’), se trata de un menú que se va a ir repitiendo constantemente hasta que el usuario introduzca la opción ‘c’ que es la opción que devuelve al usuario a la página de entrada. Consiste en un menú meramente informativo, donde se podrá consultar en caso de elegir la primera opción (‘a’), el nombre que deben de tener los archivos para que se ejecute el fichero correctamente, y un segundo apartado (‘b’) donde explica como funcionan los archivos creados.


