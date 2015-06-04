# Api Rest
## Introducción

En esta pagina de la wiki voy a explicar como se usa el Servicio REST que ofrece la aplicación, intentando que quede lo mas claro posible siendo también breve.

El funcionamiento es sencillo y se describirá mas abajo, el servidor analizará la URL  de la petición y evaluará el métodode peticion para así decidir que debe de hacer, para conocer mas sobre los [métodos de petición](https://es.wikipedia.org/wiki/Hypertext_Transfer_Protocol#M.C3.A9todos_de_petici.C3.B3n). 
Para la transferencia de datos entre el cliente y el servidor se usan estructuras JSON por su simplicidad y facilidad de uso.
La finalidad de este servidor REST no es proporcionar un acceso y control completo de la Base de datos, si no mas bien el de mover información útil entre el dispositivo móvil y la web, minimizando la carga tanto en el cliente como en el servidor.

## Uso

Nos dirigiremos siempre a [pthernandez.es/rest](http://riego.pthernandez/rest)

Podremos realizar 3 acciones GET, POST, UPDATE sobre 4 tablas aunque no estén implementados los 3 métodos sobre todas las tablas.

La finalidad de este servidor REST no es proporcionar un acceso y control completo de la Base de datos, si no mas bien el de mover información útil entre el dispositivo móvil y la web, minimizando la carga tanto en el cliente como en el servidor.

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

Los ids son automáticos por lo que no es necesario ponerlo, pero si es necesario conocer la estructura de la tabla y del objeto que se debe de crear, mas info de las tablas en esta wiki.

Para hacer una inserción POST:

> http://riego.pthernandez/rest/lectura

No es necesario poner ningún item mas, en caso de tenerlo, has escrito de mas por que el servidor no lo contempla.

Le enviaríamos un Objeto JSON, mas abajo están descritas las estructuras de los objetos que el servidor admite.

::js
{"contadori":100,"contadorf":200,"eficiencia":100,"sector":1}
