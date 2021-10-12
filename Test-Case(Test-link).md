#  Test Case (Test Link)

## Objetivo
Ejecutar un plan de pruebas para nuestro software y comprender las relaciones que existen entre cada uno de los elementos que lo componen así como también realizar las pruebas pertinentes.
## Test Rail
Cada uno de los casos de uso mencionados se registra utilizando el sistema Test Rail, y la secuencia de ejecución de las pruebas se muestra a continuación. En el software, debemos crear un nuevo proyecto en el que se almacenarán los datos que obtuvimos en la prueba de la aplicación.
### Creamos un nuevo proyecto en TestRail
Le asignamos un nombre en este caso Café Huerto, le ponemos una breve descripción.
![](https://raw.githubusercontent.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/main/wiki_imagenes/Captura%20de%20pantalla%202021-07-05%20120056.png)
### Creación de los Test Cases
Aquí agregamos los detalles del test case como son descripción, el tiempo que nos tardaremos en ejecutarlo entre otras cosas.
![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/b2fd4a763cee47142c44b6db842f6063fd9bae59/wiki_imagenes/Captura%20de%20pantalla%202021-07-05%20121201.png)
#### Implementación de los Test Cases
En este caso agregamos los Test Cases nosotros agregamos 7 casos.
![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/b2fd4a763cee47142c44b6db842f6063fd9bae59/wiki_imagenes/Captura%20de%20pantalla%202021-07-05%20150446.png)
### Creación de una nueva categoría 
Aquí agregamos una nueva categoría en el cual agregaremos nuestros casos de uso. 

![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/b2fd4a763cee47142c44b6db842f6063fd9bae59/wiki_imagenes/Captura%20de%20pantalla%202021-07-05%20151713.png)

### Definición de los casos de uso.
Aquí definimos los casos de uso, en este caso definimos si las pruebas fueron satisfactoria o fallidas  o se vuelven a ejecutar,
![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/b2fd4a763cee47142c44b6db842f6063fd9bae59/wiki_imagenes/Captura%20de%20pantalla%202021-07-05%20152234.png)
### Pruebas de Sistema
Aquí podemos observar el software nos brinda una grafica de los casos y como fue el funcionamiento de casos de prueba. 
![](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/b2fd4a763cee47142c44b6db842f6063fd9bae59/wiki_imagenes/Captura%20de%20pantalla%202021-07-05%20152201.png)

### Test Case - Sprint 2

Haciendo uso del estándar MoProSoft realizar el plan de pruebas que se piden para garantizar la correcta funcion de nuestro sistema.

En la siguiente tabla se muestra la se muestran el plan de pruebas que hemos de seguir para realizar el test.
![Plan de prueba](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/6fa1541ad013b722a889e386dc5feab2cc5c2387/wiki_imagenes/Casos%20de%20prueba/Plan%20de%20prueba.png)

El siguiente plan de prueba de caso de uso nos ayudará a identificar que el acceso de un administrador sea seguro, también de que los articulos publicados se muestren a los usuarios y se guarden en la base de datos.

![Prueba 1](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/ca792e39e85f72a793733aa85d79504fcc836cad/wiki_imagenes/Casos%20de%20prueba/HM001.png)

Al realizar la prueba en TestRail colocamos los prerequisitos que se deben de cumplir antes de reslizar las pruebas, despues colocamos los pasos que debemos de seguir, y finalmente los resultados que deseamos obtener.
![No Registrado](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/ca792e39e85f72a793733aa85d79504fcc836cad/wiki_imagenes/Casos%20de%20prueba/No%20registrado.png)

Ahora en los resultados observamos que cumple con lo esperado.
![Resultado no registrado](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/ca792e39e85f72a793733aa85d79504fcc836cad/wiki_imagenes/Casos%20de%20prueba/Resultado%20No%20registrado.png)

Procedemos a ejecutar la siguiente prueba, esta prueba consiste en que el usuario intente ingresar al sistema sin estar registrado, posteriormente hacer el registro del usuario y acceder al sistema, y finalmente comprobar que los datos se guarden en la base de datos.
![Usuario](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/HM002.png)

Procedemos a hacer la pruen¿ba en TestRail en la que colocamos los pre-requisitos, los pasos y las condiciones. 
![Usuario no registrado](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Usuario%20no%20registrado.png)

Finalmente en el test comprebamos que el proceso cumple con las condiciones establecidas.
![Usuario no registrado](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Resultado%20Usuario%20no%20registrado.png)

El siguiente test consiste en cargar articulos al carrito de compras, despues una vez dentro del carrito el usuario puede hacer modificaciones como borrar los articulos y actualizar la cantidad (al realizar este proceso se actualiza automáticamente el precio neto).
![CP carrito](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/HM003.png)

En TestRail colocamos los pre-requisitos, los pasos y los resultados esperados para el test del carrito de compras.
![Carrito de compras](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Proceso%20de%20compra.png)

Al finalizar el test comprobamos que el objetivo se cumple y se muestra el resultado.
![REsultado articulo.](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Resultado%20de%20articulo.png)

Para finalizar el test comprobamos la funcionalidad de pago con los siguientes condiciones y acciones a seguir.
![Proceso de compra](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/HM004.png)

Establecemos las condiciones para comenzar el test.
![Pago](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Concluir%20proceso%20pago.png)

Finamente los resultados no son los que se esperaban, por lo que tenemos que revisar el error y hacerlo saber al personal correspondiente para su futura corrección. En la grafica de progreso observamos los Test exitosos y los que fueron bloqueados por estar incompletos.
![Progreso](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Grafica%20de%20proceso.png)

En la siguiente grafica podemos observar los resultados exitosos de las pruebas y los resultados que aun no estan completos.
![Resultados test](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Resultado%20del%20test.png)

Tambien los resultados de los procesos individuales.
![Test 2](https://github.com/SistemasTecTlaxiaco/Proyecto-Cafe-Huerto-el-Mamey/blob/972329d23aee8c1d9668cf1cba0299e917c2c90d/wiki_imagenes/Casos%20de%20prueba/Resultado%20de%20test%202.png)