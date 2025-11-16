Práctica: Implementación de WordPress con MySQL y phpMyAdmin usando Docker Compose
1. Título

Implementación de un Servidor Web con WordPress, MySQL y phpMyAdmin mediante Contenedores Docker Compose

2. Tiempo de duración

10 minutos.

3. Fundamentos

La virtualización basada en contenedores se ha convertido en una herramienta esencial dentro del desarrollo y despliegue moderno de aplicaciones web. A diferencia de las máquinas virtuales tradicionales, los contenedores permiten ejecutar aplicaciones de manera aislada, ligera y optimizada, compartiendo el kernel del sistema operativo y reduciendo significativamente el consumo de recursos.

Docker es la tecnología líder para gestionar contenedores y se utiliza ampliamente en entornos DevOps, desarrollo web y despliegues en la nube. Una de sus herramientas más importantes es Docker Compose, que permite definir y administrar configuraciones de múltiples contenedores mediante un solo archivo en formato YML (YAML).

En esta práctica se busca implementar un entorno completo de WordPress, el CMS más utilizado del mundo, junto con una base de datos MySQL y la herramienta de administración phpMyAdmin. Este stack es uno de los más usados en entornos de desarrollo y producción debido a su facilidad de uso y modularidad.

WordPress requiere una base de datos donde almacenar entradas, usuarios, configuraciones y metadatos. MySQL es uno de los motores más compatibles y estables para esta tarea. Para facilitar la administración gráfica de la base de datos, phpMyAdmin permite realizar operaciones como crear tablas, ejecutar sentencias SQL y revisar registros desde un navegador web.

Docker Compose permite definir este conjunto de servicios en un solo archivo, incluyendo:

Imágenes a utilizar.

Variables de entorno.

Redes internas.

Volúmenes persistentes.

Puertos expuestos hacia el host.

Esto facilita la automatización del despliegue y garantiza un entorno reproducible.

4. Conocimientos previos

Para realizar esta práctica se recomienda tener claros los siguientes conceptos:

Uso básico de líneas de comando en Linux (cd, ls, mkdir, nano).

Manejo de navegador web para acceder a aplicaciones.

Conceptos básicos de:

Contenedores

Redes

Puertos

Volúmenes

Manejo elemental de Docker Desktop o Docker Engine.

Entendimiento general de archivos YML.

5. Objetivos a alcanzar

Implementar contenedores con WordPress usando Docker Compose.

Desplegar un servidor MySQL correctamente configurado.

Administrar la base de datos mediante phpMyAdmin.

Manipular volúmenes Docker para persistencia de datos.

Configurar redes internas para permitir la comunicación entre contenedores.

Comprender la estructura de un archivo docker-compose.yml.

6. Equipo necesario

Computador portátil o de escritorio con:

Windows 10/11

Linux (Ubuntu/Debian)

macOS

Docker instalado:

Docker Desktop v4.x

Ó Docker Engine + Compose Plugin

Editor de texto:

Visual Studio Code / Sublime / Bloc de notas

Conexión a Internet (para descargar las imágenes)

Cuenta en:

DockerHub (opcional)

7. Material de apoyo

Documentación oficial de Docker:
https://docs.docker.com/

Documentación de Docker Compose:
https://docs.docker.com/compose/

Documentación de WordPress:
https://wordpress.org/support/

Cheat Sheet de comandos Docker.

Guía de la asignatura.

8. Procedimiento
Paso 1. Crear el directorio del proyecto

Crear una carpeta llamada:

wordpress-docker

Paso 2. Crear el archivo docker-compose.yml

Dentro de la carpeta, crear el archivo:

docker-compose.yml

Paso 3. Escribir la configuración en YML

Copiar el siguiente contenido:

version: "3.9"

services:
  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: mysql_db
      WORDPRESS_DB_USER: wordpress_user
      WORDPRESS_DB_PASSWORD: wordpress_pass
      WORDPRESS_DB_NAME: wordpress_db
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - wpnet

  mysql_db:
    image: mysql:8.0
    container_name: mysql_server
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wordpress_user
      MYSQL_PASSWORD: wordpress_pass
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - wpnet

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin_ui
    ports:
      - "8081:80"
    environment:
      PMA_HOST: mysql_db
      PMA_USER: root
      PMA_PASSWORD: rootpass
    networks:
      - wpnet

networks:
  wpnet:

volumes:
  wordpress_data:
  mysql_data:

Paso 4. Levantar los contenedores

Ejecutar:

docker compose up -d

Paso 5. Comprobar que los servicios están corriendo

Ejecutar:

docker ps


Deberán mostrarse tres contenedores activos.

Paso 6. Acceder a WordPress

Abrir:

http://localhost:8080

Paso 7. Acceder a phpMyAdmin

Abrir:

http://localhost:8081


Ingresar con:

Usuario: root

Contraseña: rootpass

9. Resultados esperados

Al finalizar la práctica, el estudiante habrá desplegado correctamente:

Un servidor WordPress en el puerto 8080.

Una base de datos MySQL persistente mediante volumen.

Una interfaz de administración de la base de datos (phpMyAdmin) en el puerto 8081.

Comunicación interna entre los tres contenedores dentro de una red Docker.


10. Bibliografía (APA)

Docker Inc. (2024). Docker Documentation. https://docs.docker.com/

MySQL. (2024). MySQL Reference Manual. https://dev.mysql.com/doc/

phpMyAdmin. (2024). phpMyAdmin Documentation. https://www.phpmyadmin.net/docs/

WordPress Foundation. (2024). WordPress Support & Developer Docs. https://wordpress.org/support/

Zambrano, S. (2025). Práctica: Servidor Web con WordPress y Docker Compose.
