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

### Función ImprimirFichero

Cuando se solicite imprimir el fichero, el programa lo hace y detecta si alguna de las fuentes tiene un pH muy bajo o muy alto (a partir de los datos almacenados en el vector); si es así, salta un aviso, que queda impreso al final de la fila

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/imprimirficheroprogra1.png)

Al final de la tabla, se imprime un consejo para solucionar dicho problema.

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/imprimirficheroprogra2.png)

### Función CreaFichero

La función se ejecuta tras pedir el nombre del fichero, cuando se escoge la opción ’c’ del menú inicial. Se abre el archivo en formato escribir y crear, se pide el número de fuentes que tiene el barrio, número que se usa para, con ayuda de la función malloc y un puntero, dar tamaño a la estructura en la que guardar los datos y, posteriormente imprimirlos sobre el archivo .csv. 

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/creaficheroprogra.png)

Por último, se cierra el archivo.

### Función Instrucciones

Se ejecuta la función si se escoge la opción ‘d’ en el menú. Imprime un menú de posibles dudas. El menú está metido en un bucle que repite la pregunta si la opción escogida no es la opción ‘c’, salir. No devuelve nada a la main.

### Función csvAEstructura

En esta función se hace uso de fgetc, que devuelve el caracter o EOF para indicar error o final de archivo. 

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/csvAEstructura1.png)

Se clasifican los datos devueltos y se meten en una estructura auxiliar, formada por vectores de tipo char. Una vez llegado al EOF, se cierra este bucle y se abre el siguiente en el que se copian los datos a la estructura fuente, para ello se hace uso de las funciones strcpy (copia una cadena char de un nombre a otro), atoi (pasa un char a int) y atof (pasa un char a float).

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/csvAEstructura2.png)

### Funciones MenuEstadisticas y MenuEstadisticas2

Las funciones se ejecutan cuando el usuario elige el número de tablas que quiere comparar, tras ejecutar una serie de funciones anteriormente. Se imprimirán las opciones a escoger y devolverán a la main los parámetros escogidos.

### Función MediaVector

Para ejecutar esta función se necesita el número de filas, el puntero a la estructura y el parámetro escogido en MenuEstadisticas o MenuEstadisticas2. Abre un switch-case en función del parámetro, inicia un sumatorio del vector escogido por el usuario.

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/MediaVector1.png)

Al final, divide el sumatorio entre el número de fuentes, para calcular la media. Devuelve a la main la media calculada.

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/MediaVector2.png)

### Funciones OrdenarVectormM y OrdenarVectorMm

Para ejecutar esta función se necesita el número de filas, el puntero a la estructura y el parámetro escogido en MenuEstadisticas o MenuEstadisticas2. Abre un switch-case en función del parámetro, e inicia dos bucles para ordenar el vector como se haya solicitado.

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/OrdenarVectormM.png)

De menor a mayor

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/OrdenarVectorMmprogra.png)

De mayor a menor

### Función MedianaVector

Para ejecutar esta función se necesita el número de filas, el puntero a la estructura y el parámetro escogido en MenuEstadisticas o MenuEstadisticas2. Trabaja una vez está ordenado el vector. Abre un switch-case en función del parámetro, establece si el número de fuentes es par o impar y procede a calcular la mediana.

![](https://github.com/aigora/twQ103_2223-butelka_wody/blob/master/images/MedianaProgra.png)

### Funciones nChar y nFil

Funciones contador, la primera cuenta caracteres, la segunda cuenta filas en archivo .csv. Ambas devuelven el contador a la función main.
