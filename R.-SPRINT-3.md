# Sprint 3
## Diseñar, codificar, validar el login de un sistema con las siguientes características.

## OBJETIVO
• Aplicar Web Responsiva.
• Aplicar el MVC (Modelo Vista Controlador).
• Usar tablero Kanban en GitHub.
INTRODUCCION
Dentro de la práctica se menciona el MVC algo que a simple vista no se conoce, pero de esta manera es un patrón de diseño que separa el código en tres capas como se muestra alrededor de la práctica, de esta forma estandarizamos el código optimizándolo y haciendo más legible. De igual forma utilizamos el lenguaje php donde lo enfocamos.

Primero definimos
* Modelo: En la parte del modelo gestionamos todos referente a la información y la iteración de datos de nuestra aplicación, donde todas las peticiones deben pasar por esta capa.
* Controlador: Es la capa que relaciona la vista y el modelo, donde el usuario solicita información por medio de esta vista, y esta hace la petición al controlador.
* Vista: Muestra la ubicación de la información formateada, donde el usuario solicita la demás información.

En el desarrollo de aplicaciones web grandes, debe ser recompensado por los innumerables beneficios de utilizar este patrón de diseño MVC, como son:
* Aplica el modularidad y la participación de aplicación.
* Aumenta la creación de roles específicos en el desarrollo.
* Aumenta la capacidad de gestión de código.
* Aumento de extensibilidad del código.

## DESARROLLO
### 1. Aplicación Web Responsiva
Para la elaboración de esta práctica se en cuanta los requisitos que piden la mayoría de los navegadores y uno de esos requisitos son las paginas responsivas, es por ello que tenemos la necesidad de mostrarle al usuario la información independientemente de donde consulte la información. Como se pude ver en la imagen nuestra página se adapta a cualquier tipo de pantalla independientemente de su tamaño, tenemos las vistas de cómo se verían desde un iPhone, un dispositivo Android, tabletas y en pantallas de una laptop, este modelo se adapta a muchos mas tamaños. 

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Responsiva%201.png)

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Responsiva%202.png)

Estructura
De esta manera se vería la información dentro de la tienda.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Responsiva%203.png)

Ahora procedemos explicar la estructura de nuestro proyecto, en la raíz de nuestra carpeta de app tenemos la el documento ‘inicio.php’ el cual se va a encargar los archivos principales del programa, estos archivos son los encargados de transportar la información entre las distintas capas.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Codigo%201.png)

A la izquierda se puede observar la estructura de nuestro proyecto, vemos que están separados por carpetas, por un lado tenemos los controladores los cuales son el intermediario entre la vista y el modelo y decir que los modelos con los encargados de gestionar el flujo de información entre una vista y un modelo, el modelo es el encargado de gestionar la información que recibe el sistema y enviarla o obtener la de la base de datos, y por otro lado tenemos las vista que son la interfaz que se muestra al usuario y es la misma que muestra la información y capta los datos en caso de requerirlo.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/Codigo%2051.png)

En la carpeta de controladores tenemos todos los controladores de nuestro proyecto, la función de cada uno de estos es independiente uno del otro y 
cada uno de estos se comunica con su modelo correspondiente que es el que le envía la información para que el controlador sigan el flujo de información según la información que se esté manejando, por ejemplo si se manejan datos de os productos estos datos tendrán su propio controlador, sus propios modelos para el procesamiento de los datos y sus propias vistas.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/codigo%202.png)

Después tenemos los modelos, la función de cada modelo es la de procesar los datos que se envían de las vistas para después mandarlas a la base de datos o volverla a mostrar en pantalla, al igual que los controladores los modelos son independientes y solo se comunican con otros modelos que manejen los mismos datos.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/codigo%203.png)

Después tenemos las vistas, estas son la interfaz gráfica que se muestra al usuario en las que se coloca la información que se va a mostrar y en donde el usuario puede insertar los datos que el sistema le pida y después enviarlas al modelo correspondiente para que este procese los datos y la envía en la base de datos en case de requerirlo.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/codigo%204.png)

En la raíz de la carpeta public tenemos el siguiente .htaccess el cual es el encargado de direccionar al usuario a esta base para que no pueda acceder a los demás archivos del sistema, además de que no muestre ningún error en caso de que una página dentro de la tienda no exista, estas líneas de código nos mantienen siempre en esta base.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/codigo%205.png)

Este otro código “.htaccess” es encargado de que todos los datos que el usuario envía los reciba la carpeta public y de esta manera el usuario no tiene acceso a los archivos del sistema que están en la carpeta app. En donde tenemos la lógica del sistema.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/codigo%206.png)

En la carpeta ‘libs’ tenemos todo lo relacionado con la base de datos, como por ejemplo la conexión con la base de datos, los mensajes que lanzara el sistema en caso de que haya un error en la conexión, tenemos las validaciones de los datos en caso de que el usuario inserte datos que el sistema no acepte y se interceptan palabras propias de SQL que puedan poner en peligro la integridad de los datos dentro del sistema, en esta carpeta encontramos archivos que son los encargados de redireccionar las vistas y los modelos entre si.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/codigo%207.png)

### 2. Modelo arquitectónico MVC (Modelo Vista Controlador)

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/1.png)

Aquí se muestra la estructura que se emplea en un MVC donde definimos los controladores, las librerías, los modelos, la base de datos, las vistas empleadas y con ello se van empleando, de esta manera cada uno de los directorios contienen algunos de los archivos de los mismos.

Tablero de Kanban de GitHub con las actividades asignadas a Front-end

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/2.png)

En la parte del tablero kanban lo usamos para asignar las tareas correspondientes, ya sea a los compañeros del equipo o simplemente para que estos puedan ver cuales son las siguientes en realizar.

### Diseñar y mejorar el mockup que fue realizado en el sprint anterior, validarlo con el cliente

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/3.png)

Esta parte solamente damos un vistazo previo de cómo se observan la página de manera que se aprecia de las implementaciones que hacemos, la parte de validarlo con el cliente es algo complicado debido a los tiempos de entrega. Pero el líder en esta parte lo valida de forma que es correcta.

### Configuración de ambiente local con Xampp y git para codificar el login en computadoras locales.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/4.png)

La manera del servidor local es algo simple debido a que solo usamos un servidor local el cual es llamado XAMPP donde lo configuramos en su puerto para que pueda acceder a la base de datos de esta manera que se muestre.

### Probar el login final y validar con el cliente final.

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/Desarrollo/wiki_imagenes/5.png)

Al final queda de esta manera donde se muestra la vista previa, en la parte de estilos aún queda por definirlo como tal, pero se muestra de forma funcional y que cumple con el objetivo predeterminado. Referente a resultados es completamente dirigible pero aun seguimos en la fase de ir mejorando el proyecto para que pueda ir subiendo y mejorando el nivel de la calidad de nuestro proyecto.



