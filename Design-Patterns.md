# Patrones utilizados

## DAO (DATA ACCESS OBJECT)

¿Que es DAO?

Significa objeto de acceso a datos. Suministra una interfaz común entre la aplicación y uno o más dispositivos de almacenamiento de datos, tales como una Base de datos o un archivo.

![dao_pattern_uml_diagram](https://user-images.githubusercontent.com/24251638/72962167-8fbfab00-3d81-11ea-9488-7030f6970894.jpg)
 
¿Cuando Ocuparlo?

El problema que viene a resolver este patrón es netamente el acceso a los datos, que básicamente tiene que ver con la gestión de diversas fuentes de datos y además abstrae la forma de acceder a ellos.
De esta manera, el servicio permanece completamente en la oscuridad sobre cómo se realizan las operaciones de bajo nivel para acceder a la base de datos. Ocupa el principio de separación de lógica.

## DTO (DATA TRANSFER OBJECT)

¿Que es DTO ?

Es un objeto que transporta datos entre procesos.

![transferobject_pattern_uml_diagram](https://user-images.githubusercontent.com/24251638/72962023-1e7ff800-3d81-11ea-8866-1df9dd9411ef.jpg)

¿Cuando Ocuparlo?

La motivación de su uso tiene relación con el hecho que la comunicación entre procesos se realiza generalmente mediante interfaces remotas (por ejemplo, servicios web), donde cada llamada es una operación costosa.​ Como la mayor parte del costo de cada llamada está relacionado con la comunicación de ida y vuelta entre el cliente y servidor, una forma de reducir el número de llamadas es usando un objeto (el DTO) que agrega los datos que habrían sido transferidos por cada llamada, pero que son entregados en una sola llamada.