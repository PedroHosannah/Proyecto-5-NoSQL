# Proyecto 5: NoSQL

Este proyecto corresponde a la parte de NoSQL del módulo de bases de datos. El objetivo ha sido crear una API REST con Node.js, Express y MongoDB para gestionar películas y la información de los cines donde se van a emitir.

En este proyecto he trabajado con una base de datos NoSQL en MongoDB. La API permite realizar un CRUD completo sobre películas, es decir, consultar, crear, modificar y eliminar documentos de la colección `movies`.

También he usado Postman para comprobar que las rutas funcionan correctamente y MongoDB Compass para verificar que los datos se guardan en la base de datos.

## Tecnologías utilizadas

- Node.js
- Express
- MongoDB
- Mongoose
- MongoDB Compass
- Postman
- Visual Studio Code
- npm

## Estructura del proyecto

```text
Movies-Proyecto5-NoSQL
├── src
│   ├── config
│   │   └── db.js
│   ├── controllers
│   │   └── movie.controller.js
│   ├── models
│   │   └── movie.model.js
│   └── routes
│       └── movie.routes.js
├── capturas
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js
```

## Descripción de carpetas y archivos

La carpeta `src/config` contiene la conexión con MongoDB.

La carpeta `src/models` contiene el modelo de datos de las películas.

La carpeta `src/controllers` contiene las funciones que se ejecutan cuando se llama a cada ruta.

La carpeta `src/routes` contiene las rutas de la API relacionadas con las películas.

La carpeta `capturas` contiene las pruebas realizadas en Postman, MongoDB Compass y el arranque del servidor.

El archivo `server.js` es el punto principal del proyecto. Desde ahí se arranca el servidor, se conecta la base de datos y se cargan las rutas.

## Instalación

Para instalar las dependencias del proyecto hay que ejecutar:

```bash
npm install
```

En mi caso, si PowerShell bloquea el comando `npm`, también se puede ejecutar de esta forma:

```bash
npm.cmd install
```

## Ejecución del proyecto

Para arrancar el servidor en modo desarrollo he usado:

```bash
npm run dev
```

Si PowerShell bloquea `npm`, se puede usar:

```bash
npm.cmd run dev
```

También se puede arrancar de forma normal con:

```bash
npm start
```

Cuando el proyecto arranca correctamente, en la terminal aparece un mensaje parecido a este:

```text
Servidor funcionando en http://localhost:3000
Conexión correcta con MongoDB
```

## Conexión a MongoDB

La conexión local utilizada para el proyecto es:

```text
mongodb://localhost:27017/movies_db
```

Para la configuración se puede crear un archivo `.env` a partir de `.env.example` con este contenido:

```env
PORT=3000
MONGO_URI=mongodb://localhost:27017/movies_db
```

El archivo `.env` no se sube al repositorio porque está incluido en `.gitignore`.

## Modelo de datos

Cada película guarda información básica de la película y también información del cine donde se va a emitir.

Ejemplo de documento:

```json
{
  "title": "Interstellar",
  "director": "Christopher Nolan",
  "year": 2014,
  "genre": "Ciencia ficción",
  "duration": 169,
  "cinema": {
    "name": "Cine Gran Vía",
    "city": "Madrid",
    "room": "Sala 1"
  },
  "schedule": "20:30"
}
```

## Endpoints de la API

### Comprobar que la API funciona

```http
GET http://localhost:3000/
```

Esta ruta sirve para comprobar que el servidor está arrancado correctamente.

### Obtener todas las películas

```http
GET http://localhost:3000/api/movies
```

Devuelve todas las películas guardadas en la colección `movies`.

### Obtener una película por ID

```http
GET http://localhost:3000/api/movies/:id
```

Devuelve una película concreta usando su identificador de MongoDB.

### Crear una película

```http
POST http://localhost:3000/api/movies
```

Ejemplo de JSON usado en Postman:

```json
{
  "title": "Interstellar",
  "director": "Christopher Nolan",
  "year": 2014,
  "genre": "Ciencia ficción",
  "duration": 169,
  "cinema": {
    "name": "Cine Gran Vía",
    "city": "Madrid",
    "room": "Sala 1"
  },
  "schedule": "20:30"
}
```

Cuando la película se crea correctamente, la API devuelve el estado `201 Created` y muestra la película guardada con su `_id`.

### Actualizar una película

```http
PUT http://localhost:3000/api/movies/:id
```

Ejemplo de JSON usado para modificar una película:

```json
{
  "title": "Interstellar",
  "director": "Christopher Nolan",
  "year": 2014,
  "genre": "Ciencia ficción",
  "duration": 169,
  "cinema": {
    "name": "Cine Callao",
    "city": "Madrid",
    "room": "Sala 3"
  },
  "schedule": "22:00"
}
```

En esta prueba modifiqué los datos del cine, cambiando el nombre del cine, la sala y el horario.

### Eliminar una película

```http
DELETE http://localhost:3000/api/movies/:id
```

Esta ruta elimina una película usando su `_id`.

Después de eliminarla, hice una petición `GET` para comprobar que la colección volvía a estar vacía.

## Control de errores

El proyecto incluye control de errores básico.

Por ejemplo, si se intenta crear una película sin un campo obligatorio, la API devuelve un error `400 Bad Request`.

También se controla el caso en el que se intenta actualizar o eliminar una película con un ID que no existe. En ese caso, la API devuelve un mensaje indicando que no se ha encontrado ninguna película con ese ID.

## Pruebas realizadas

Las pruebas las he realizado con Postman. He comprobado las siguientes operaciones:

1. Comprobar que la API funciona.
2. Obtener películas cuando la colección está vacía.
3. Crear una película con `POST`.
4. Obtener películas después de crear una película.
5. Actualizar una película con `PUT`.
6. Eliminar una película con `DELETE`.
7. Comprobar que la colección queda vacía después del borrado.
8. Verificar en MongoDB Compass que los datos se guardan en `movies_db`.
9. Probar un error controlado enviando una petición incorrecta.

## Capturas del proyecto

Las capturas están guardadas dentro de la carpeta `capturas`.

Capturas realizadas:

```text
00_api_funcionando.png
01_get_movies_vacio.png
02_post_movie.png
03_get_movies_con_datos.png
04_put_movie.png
05_delete_movie.png
06_get_movies_final.png
07_servidor_arrancado.png
08_mongodb_compass.png
09_error_post_movie.png
```

Las capturas muestran el funcionamiento de la API, las pruebas realizadas en Postman, el servidor arrancado y la información guardada en MongoDB Compass.

## Archivos que no se suben al repositorio

No se suben al repositorio:

```text
node_modules/
.env
```

La carpeta `node_modules` no se sube porque se puede volver a generar ejecutando `npm install`.

El archivo `.env` no se sube porque contiene la configuración local del proyecto.

## Conclusión

Con este proyecto he practicado el uso de bases de datos NoSQL con MongoDB y la creación de una API REST con Node.js y Express.

He creado una colección de películas, he conectado el proyecto con MongoDB, he organizado el código en rutas, modelo y controlador, y he probado el CRUD completo usando Postman.

## Autor

Pedro Hosannah