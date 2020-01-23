# Patrones utilizados

## DAO (DATA ACCESS OBJECT)

### ¿Que es DAO?

Significa objeto de acceso a datos. Suministra una interfaz común entre la aplicación y uno o más dispositivos de almacenamiento de datos, tales como una Base de datos o un archivo.

![dao_pattern_uml_diagram](https://user-images.githubusercontent.com/24251638/72962167-8fbfab00-3d81-11ea-9488-7030f6970894.jpg)
 
### ¿Cuando Ocuparlo?

El problema que viene a resolver este patrón es netamente el acceso a los datos, que básicamente tiene que ver con la gestión de diversas fuentes de datos y además abstrae la forma de acceder a ellos.
De esta manera, el servicio permanece completamente en la oscuridad sobre cómo se realizan las operaciones de bajo nivel para acceder a la base de datos. Ocupa el principio de separación de lógica.

### Uso en el proyecto

![dao](https://user-images.githubusercontent.com/24251638/72963327-fc887480-3d84-11ea-9ce5-a6f746d18f56.jpg)

***

## DTO (DATA TRANSFER OBJECT)

### ¿Que es DTO ?

Es un objeto que transporta datos entre procesos.

![transferobject_pattern_uml_diagram](https://user-images.githubusercontent.com/24251638/72962023-1e7ff800-3d81-11ea-8866-1df9dd9411ef.jpg)

### ¿Cuando Ocuparlo?

La motivación de su uso tiene relación con el hecho que la comunicación entre procesos se realiza generalmente mediante interfaces remotas (por ejemplo, servicios web), donde cada llamada es una operación costosa.​ Como la mayor parte del costo de cada llamada está relacionado con la comunicación de ida y vuelta entre el cliente y servidor, una forma de reducir el número de llamadas es usando un objeto (el DTO) que agrega los datos que habrían sido transferidos por cada llamada, pero que son entregados en una sola llamada.

### Uso en el proyecto

![dao](https://user-images.githubusercontent.com/24251638/72963327-fc887480-3d84-11ea-9ce5-a6f746d18f56.jpg)

***

## FACADE

### ¿Que es Facade?

Fachada es un patrón de diseño estructural que proporciona una interfaz simplificada para una biblioteca, un marco o cualquier otro conjunto complejo de clases.

![structure](https://user-images.githubusercontent.com/24251638/72963154-74a26a80-3d84-11ea-8825-f34459a8ecf6.png)

### ¿Cuando Ocuparlo?

Una fachada es una clase que proporciona una interfaz simple a un subsistema complejo que contiene muchas partes móviles. Una fachada puede proporcionar una funcionalidad limitada en comparación con trabajar directamente con el subsistema. Sin embargo, incluye solo aquellas características que realmente interesan a los clientes.
Tener una fachada es útil cuando necesita integrar su aplicación con una biblioteca sofisticada que tiene docenas de características, pero solo necesita un poco de su funcionalidad.

### Uso en el proyecto

![facade](https://user-images.githubusercontent.com/24251638/72963325-fbefde00-3d84-11ea-8783-92f78e3791c9.jpg)

***

## STATE

### ¿Que es State?

State es un patrón de diseño de comportamiento que permite que un objeto altere su comportamiento cuando cambia su estado interno. Parece que el objeto cambió su clase

![state](https://user-images.githubusercontent.com/24251638/72963455-5c7f1b00-3d85-11ea-812b-9918ed725834.png)

### ¿Cuando Ocuparlo?

El patrón de estado sugiere que cree nuevas clases para todos los estados posibles de un objeto y extraiga todos los comportamientos específicos del estado en estas clases.
En lugar de implementar todos los comportamientos por sí solo, el objeto original, llamado contexto , almacena una referencia a uno de los objetos de estado que representa su estado actual y delega todo el trabajo relacionado con el estado a ese objeto.

### Uso en el proyecto

![state](https://user-images.githubusercontent.com/24251638/72963326-fc887480-3d84-11ea-9df1-38d8b34a0168.jpg)


