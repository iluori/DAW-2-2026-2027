
# 🐳 UD3 - Persistencia y almacenamiento de datos en Docker

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

##Introducción

En esta tercera unidad hemos aprendido a gestionar el almacenamiento de datos en Docker, utilizando diferentes mecanismos que permiten conservar la información independientemente del ciclo de vida de los contenedores.

## Contenidos trabajados

- Almacenamiento de datos dentro de los contenedores
- Persistencia de datos
- Volúmenes Docker
- Montajes de enlace (Bind Mounts)
- Diferencias entre Volumes y Bind Mounts
- Creación, inspección y eliminación de volúmenes
- Asociación de almacenamiento a contenedores
- Recuperación de datos entre contenedores
- Importancia de las copias de seguridad

## Actividad realizada

### Actividad 01 - Persistencia y almacenamiento de datos en Docker

Creación de un servidor web Nginx y comprobación de la persistencia de datos mediante volúmenes Docker.

Durante esta práctica he trabajado:

- Creación y ejecución de un contenedor Nginx.
- Personalización del archivo `index.html`.
- Comprobación de la pérdida de datos al eliminar un contenedor.
- Creación e inspección de un volumen Docker.
- Asociación del volumen a un contenedor.
- Almacenamiento de una página web personalizada.
- Recuperación de los datos desde un nuevo contenedor.
- Limpieza de los recursos utilizados.

## Resultado de la práctica

He conseguido conservar una página web personalizada aunque se elimine el contenedor original, recuperando su contenido mediante el mismo volumen Docker.
Esta práctica me ha permitido comprender la importancia de separar los datos del ciclo de vida de los contenedores.
