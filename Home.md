![Logo](https://github.com/aigora/twQ103-empresa-quimica/blob/master/logo.png)
![Diagrama de flujo](https://github.com/aigora/twQ103-empresa-quimica/blob/master/diagrma%20de%20flujo.png)

**Los objetivos de la empresa son los siguientes:**

* 	Que la empresa disponga de la mejor plantilla posible de esta manera el menú dará la opción de contratar y despedir a los trabajadores que sean necesarios. Poder contratar y de esta manera tener un mejor rendimiento.
* 	Al tratarse de una empresa química el principal cometido de esta es poder vender productos, así como poder comprarlos Y generar un mercado más competente en el sector químico ingenieril.
* 	Además, el menú permite la opción deber tanto el inventario y el stock de los productos químicos que se tratan en la empresa.
* 	Por otro lado, se da la opción de poder ver cuál es la plantilla de trabajadores que posee dicha compañía y así poder ver cuáles son sus necesidades entorno a la eficiencia de sus trabajadores.

**Uso del programa **

Una vez inicializado el programa, este ofrecerá un menú con las diferentes opciones que el usuario podrá elegir. En primer lugar, el jefe de la empresa tendrá la opción de contratar trabajadores, pidiéndole el nombre, el apellido, el DNI y el teléfono del trabajado. Esto lo hará a través de un fichero. Por otro lado, en segundo lugar, podrá de la misma manera despedir a un trabajador. Esta opción también utilizará un fichero. En tercer lugar, aparecerá la opción de vender productos, los cuales se encuentran almacenados en el stock de la empresa. En cuarto lugar, se podrán comprar productos.  Finalmente, en las dos últimas opciones del menú se podrá consultar el stock de los productos químicos y revisar la plantilla de trabajadores. Aunque si no se quiere ejecutar ninguna de estas 6 opciones, podrá salirse del programa de la empresa química. Por otro lado, cada vez que se ejecute una de estas 6 opciones, volverá a aparecer el menú dando de nuevo a elegir la opción deseada.

**ELABORACIÓN DEL TRABAJO:**

Empezamos el trabajo definiendo las opciones con un condicional de tipo switch-case, que esta formado con 6 casos, anteriormente explicados. Después definimos las estructuras la primera llamada trabajador que está conformada con dos cadenas de caracteres y tres números enteros, y la segunda llamada producto conformada con dos números enteros. Creamos el fichero llamada fichero, el vector de estructuras llamado plantilla e inicializamos en el main la estructura producto.
Para almacenar los datos en el vector plantilla y también guardarlos en el fichero lo primero que hicimos fue abrir el fichero en modo lectura y ver cuantas lineas tiene para después de cerrarlo pidamos por pantalla los datos para rellenar la estructura, como el nombre, el apellido... Después abrimos de nuevo el fichero pero en modo escritura y almacenamos los datos pedidos anteriormente en el fichero y cerramos el fichero. 
Para poder despedir a los trabajadores se ha incluido en el vector de estructuras un numero entero que se llama fuera que al principio esta inicializado a 1 que quiere decir que estas contratado pero si estas despedido es 0,después hicimos lo mismo que antes, abrimos el fichero en modo lectura, leímos cuantas lineas tenía el fichero y después lo cerramos. Después se pide por pantalla el nombre del empleado que se desee despedir y con la ayuda de la librería string se compara todos los nombres almacenados en la estructura de plantilla para ver si coincide con algún trabajador y si es así en su apartado del vector llamado fuera se cambia de 1 a 0, porque abrimos de nuevo el fichero en modo escritura y volvemos a escribir todos los datos en el fichero, elegimos esta opción porque eliminar datos de un fichero sin punteros nos resultó muy complicado. 
Para comprar y vender productos pedimos por pantalla el código y el numero de unidades que se desea vender o comprar y con condicionales if else, sumamos o restamos en el vector producto, no lo hemos podido guardar en un fichero debido a que modificar datos como hemos dicho anteriormente es muy difícil. 
La función que hemos puesto es de tipo int y nos muestra el menú de opciones y pide por pantalla la opción que es del 1 al 7 que es lo que devuelve al main.

