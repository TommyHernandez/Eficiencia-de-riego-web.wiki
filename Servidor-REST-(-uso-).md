# Uso  Servidor Rest
## Introducción

En esta página de la wiki voy a explicar cómo se usa el Servicio REST que ofrece la aplicación, intentando que quede lo más claro posible siendo también breve.

El funcionamiento es sencillo y se describirá más abajo, el servidor analizará la URL  de la petición y evaluará el método de petición para así decidir que debe de hacer, para conocer más sobre los [métodos de petición](https://es.wikipedia.org/wiki/Hypertext_Transfer_Protocol#M.C3.A9todos_de_petici.C3.B3n). 
Para la transferencia de datos entre el cliente y el servidor se usan estructuras JSON por su simplicidad y facilidad de uso.
La finalidad de este servidor REST no es proporcionar un acceso y control completo de la Base de datos, si no más bien el de mover información útil entre el dispositivo móvil y la web, minimizando la carga tanto en el cliente cómo en el servidor.

## Uso

Nos dirigiremos siempre a [pthernandez.es/rest](http://riego.pthernandez/rest)

Podremos realizar 3 acciones GET, POST, PUT sobre 4 tablas aunque no estén implementados los 3 métodos sobre todas las tablas.

La finalidad de este servidor REST no es proporcionar un acceso y control completo de la Base de datos, si no más bien el de mover información útil entre el dispositivo móvil y la web, minimizando la carga tanto en el cliente cómo en el servidor.

### Estructura de la petición
> 
http://riego.pthernandez/rest/tabla/[id1]/[id2]
> 
Siendo tabla siempre obligatoria y los id opcionales.

### GET
Usaremos Get para pedir información del servidor.
> http://riego.pthernandez/rest/lecturas/

Devolverá un objeto JSON con un listado de lecturas.

Si queremos pedir Lecturas entre 2 ids usariamos:

> http://riego.pthernandez/rest/lectura/1/6

Y esto nos devolvería un listado de las lecturas entre la 1 y la 6 ambas incluidas.

### POST

Usaremos POST para insertar datos en el servidor.

**IMPORTANTE** Tan solo se pueden hacer inserciones de Usuario, lecturas y reportes

Los ids son automáticos por lo que no es necesario ponerlo, pero si es necesario conocer la estructura de la tabla y del objeto que se debe de crear, más info de las tablas en esta wiki.

Para hacer una inserción POST:

> http://riego.pthernandez/rest/lectura

No es necesario poner ningún item más, en caso de tenerlo, has escrito de más el servidor no lo contempla.

Le enviaríamos un Objeto JSON, más abajo están descritas las estructuras de los objetos **que el servidor admite**.

``
{"contadori":100,"contadorf":200,"eficiencia":100,"sector":1}
``

### PUT

Usaremos PUT para actualizar.
**IMPORTANTE** Solo se pueden actualizar los reportes, no contemplamos más necesidades de actualización desde la APP que esta y el estado del riego que aún no esta implementado y qué puede lo esté en el futuro.

El único campo que se actualzia desde la app con PUT es, el estado del reporte.

> http://riego.pthernandez/rest/reportes

``
{"estado":"resuelta"}
``

Los 3 estados que admite son:

- Nueva ( es el estado base de todos los reportes al crearse)

- Abierta (Se usa para indicar que se esta trabajando en resolver esa incidencia)

- Resuelta (obvio ¿no?)

## Estructuras JSON para las distintas tablas