# U4 - A4 Despliegue de Producción del Mini-Sistema de Videojuegos

## Desarrollo de la actividad

Para esta actividad utilicé el proyecto de videojuegos que había realizado anteriormente. Configuré Dockerfile y Docker Compose para ejecutar la aplicación con Flask, Gunicorn y una base de datos MySQL, manteniendo el diseño original del sistema.

## Despliegue de la aplicación

Para desplegar la aplicación, inicié Docker Desktop y ejecuté el siguiente comando desde CMD, dentro de la carpeta del proyecto:

docker compose up --build -d

Verifiqué que los contenedores estuvieran funcionando con:

docker compose ps

Posteriormente, accedí a Python dentro del contenedor para crear las tablas de la base de datos:

docker compose exec web python

from app import app, db

with app.app_context(): db.create_all()

Salí de Python con el comando:

exit()

Finalmente, ingresé a http://localhost para comprobar el funcionamiento de la aplicación.

## Variables de entorno

Utilicé DATABASE_URL para establecer la conexión con MySQL y SECRET_KEY para manejar las sesiones de los usuarios. También configuré FLASK_ENV para el entorno de producción.

Para MySQL utilicé las variables MYSQL_ROOT_PASSWORD, MYSQL_DATABASE, MYSQL_USER y MYSQL_PASSWORD, las cuales permiten configurar la base de datos y sus credenciales.

## Evidencias de funcionamiento

### Registro de usuario

![Registro](capturas/registro_usuario.JPG)

![Registro exitoso](capturas/registro_exitoso.JPG)

### Creación y listado de videojuegos

![Agregar videojuego](capturas/agregar_juego.JPG)

![Listado](capturas/lista_juegos.JPG)

### Edición de videojuegos

![Editar videojuego](capturas/editar_juego.JPG)

![Resultado](capturas/resultado_despues_de_editar.JPG)