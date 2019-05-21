![Logo](https://github.com/aigora/twQ103-empresa-quimica/blob/master/logo.png)
![Diagrama de flujo](https://github.com/aigora/twQ103-empresa-quimica/blob/master/diagrma%20de%20flujo.png)

**Los objetivos de la empresa son los siguientes:**

* 	Que la empresa disponga de la mejor plantilla posible de esta manera el menú dará la opción de contratar y despedir a los trabajadores que sean necesarios. Poder contratar y de esta manera tener un mejor rendimiento.
* 	Al tratarse de una empresa química el principal cometido de esta es poder vender productos, así como poder comprarlos Y generar un mercado más competente en el sector químico ingenieril.
* 	Además, el menú permite la opción deber tanto el inventario y el stock de los productos químicos que se tratan en la empresa.
* 	Por otro lado, se da la opción de poder ver cuál es la plantilla de trabajadores que posee dicha compañía y así poder ver cuáles son sus necesidades entorno a la eficiencia de sus trabajadores.

**USO DEL PROGRAMA**

Una vez inicializado el programa, este ofrecerá un menú con las diferentes opciones que el usuario podrá elegir:
1. EL jefe tiene la posibilidad de contratar personal, el programa le pedirá por pantallas los siguientes datos del nuevo empleado: el nombre, el apellido, DNI y teléfono de contacto.
1. El jefe puede despedir a sus empleados, el programa solo le pedirá el nombre del que desea despedir y se le cambiará de un 1 a 0 en el fichero. 
1. El jefe puede comprar productos para su empresa de química, puede comprar: Ácido sulfúrico insertando el código 1515,  ácido nítrico con el código 9191 y etanol con el código 3131.
1. El jefe puede vender productos de su empresa de química, puede comprar: Ácido sulfúrico insertando el código 1515,  ácido nítrico con el código 9191 y etanol con el código 3131.
1. El jefe puede comprobar el stock de productos que tiene en su almacen.
1. El jefe puede comprobar la lista de trabajadores de su empresa, si aparece un 1 al lado de cada trabajador es que sigue trabajando en su empresa y si aparece un 0 es que fue despedido.

**ELABORACIÓN DEL TRABAJO:**

Empezamos el trabajo definiendo las opciones con un condicional de tipo switch-case, que esta formado con 6 casos, anteriormente explicados. Después definimos las estructuras la primera llamada trabajador que está conformada con dos cadenas de caracteres y tres números enteros, y la segunda llamada producto conformada con dos números enteros. Creamos el fichero llamada fichero, el vector de estructuras llamado plantilla e inicializamos en el main la estructura producto.
Para almacenar los datos en el vector plantilla y también guardarlos en el fichero lo primero que hicimos fue abrir el fichero en modo lectura y ver cuantas lineas tiene para después de cerrarlo pidamos por pantalla los datos para rellenar la estructura, como el nombre, el apellido... Después abrimos de nuevo el fichero pero en modo escritura y almacenamos los datos pedidos anteriormente en el fichero y cerramos el fichero. 
Para poder despedir a los trabajadores se ha incluido en el vector de estructuras un numero entero que se llama fuera que al principio esta inicializado a 1 que quiere decir que estas contratado pero si estas despedido es 0,después hicimos lo mismo que antes, abrimos el fichero en modo lectura, leímos cuantas lineas tenía el fichero y después lo cerramos. Después se pide por pantalla el nombre del empleado que se desee despedir y con la ayuda de la librería string se compara todos los nombres almacenados en la estructura de plantilla para ver si coincide con algún trabajador y si es así en su apartado del vector llamado fuera se cambia de 1 a 0, porque abrimos de nuevo el fichero en modo escritura y volvemos a escribir todos los datos en el fichero, elegimos esta opción porque eliminar datos de un fichero sin punteros nos resultó muy complicado. 
Para comprar y vender productos pedimos por pantalla el código y el numero de unidades que se desea vender o comprar y con condicionales if else, sumamos o restamos en el vector producto, no lo hemos podido guardar en un fichero debido a que modificar datos como hemos dicho anteriormente es muy difícil. 
La función que hemos puesto es de tipo int y nos muestra el menú de opciones y pide por pantalla la opción que es del 1 al 7 que es lo que devuelve al main.

