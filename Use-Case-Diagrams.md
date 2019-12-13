![1](https://user-images.githubusercontent.com/24251638/70762890-4579f180-1d20-11ea-829b-5ad91f0449be.jpg)

| Id Nombre | CU-01 Consulta Parqueo |
|------:| -----------:|
| Creado Por | Cristian Apolo,Jefferson Sarango|
| Fecha | 12/12/2019 |
| Actor Principal | Usuario |
| Descripción | El usuario podrá consultar los parqueaderos disponibles que estén más cercanos a su ubicación en donde podrá visualizar el estado del parqueadero que puede ser libre o ocupado como otros datos como  nombre de la empresa y los servicios adicionales que ofrece además del precio mínimo que cobra el parqueadero ya sea por horas o por fracción  y la dirección exacta del lugar donde está ubicado  |
| Disparador | El usuario quiere consultar los parqueaderos más cercanos a su ubicación. |
| Precondiciones | Estar dentro de la plataforma web de usuario |
| Postcondiciones | El usuario podrá elegir entre distintas alternativas de locales que ofrecen el servicio de parqueaderos |
| Flujo normal | Consultar  Parqueadero.|
| |debe de estar activado la ubicación del dispositivo|
| |El sistema presenta una opción de buscar parqueaderos disponibles | 
| |el sistema calcula los parqueaderos más cercanos en un rango de 5 km|
| |el sistema presenta los parqueaderos más cercanos|
| |el usuario puede visualizar cada uno de los parqueaderos |
| |al elegir un parqueadero se le presenta dirección,nombre dela empresa, espacios disponibles(ocupado,libre),servicios | || adicionales,valores mínimos(hora,fracción)|
| |el usuario solo podrá visualizar|
| Flujos alternos | al no permitir la ubicación del dispositivos se le presentaran todas las empresas que están registradas en el sistema |
| Prioridad | Alta |

![2](https://user-images.githubusercontent.com/24251638/70762891-46128800-1d20-11ea-8f96-ca9207033599.jpg)

| Option | Description |
|------:| -----------:|
| data | path to data files to supply the data that will be passed into templates. |
| engine | engine to be used for processing templates. Handlebars is the default. |
| ext | extension to be used for dest files. |
