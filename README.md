# Trabajo Práctico: Levantar bases de datos con Docker Compose

## Descripción

Este trabajo práctico consiste en la creación de un entorno de contenedores utilizando Docker Compose para levantar dos servicios de bases de datos:

* MySQL
* MongoDB

El objetivo principal es configurar ambos servicios de manera sencilla y automatizada, permitiendo la persistencia de datos y el uso de variables de entorno para la configuración.

---

# Objetivos del trabajo

* Crear un entorno multi-contenedor utilizando Docker Compose.
* Levantar un contenedor con MySQL.
* Levantar un contenedor con MongoDB.
* Configurar puertos de acceso para ambas bases de datos.
* Persistir los datos mediante volúmenes Docker.
* Utilizar variables de entorno mediante un archivo `.env`.

---

# Tecnologías utilizadas

* Docker
* Docker Compose
* MySQL 8
* MongoDB 7

---

# Estructura del proyecto

```text
/docker-bases-datos
│
├── .env
└── docker-compose.yml
```

---

# Archivo `.env`

Este archivo contiene las variables de entorno utilizadas para configurar las credenciales y parámetros de las bases de datos.

```env
# MYSQL
MYSQL_ROOT_PASSWORD=root123
MYSQL_DATABASE=empresa
MYSQL_USER=usuario
MYSQL_PASSWORD=clave123

# MONGODB
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=mongo123
```

---

# Archivo `docker-compose.yml`

El archivo Docker Compose define los servicios, puertos, variables de entorno y volúmenes utilizados en el proyecto.

```yaml
services:

  mysql:
    image: mysql:8
    container_name: mysql_container
    restart: always
    env_file:
      - .env
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  mongodb:
    image: mongo:7
    container_name: mongo_container
    restart: always
    env_file:
      - .env
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mysql_data:
  mongo_data:
```

---

# Funcionalidades implementadas

## MySQL

* Contenedor basado en la imagen oficial `mysql:8`
* Acceso mediante el puerto `3306`
* Persistencia de datos mediante volumen Docker
* Configuración mediante variables de entorno

## MongoDB

* Contenedor basado en la imagen oficial `mongo:7`
* Acceso mediante el puerto `27017`
* Persistencia de datos mediante volumen Docker
* Configuración mediante variables de entorno

---

# Comandos utilizados

## Levantar los contenedores

```bash
docker compose up -d
```

## Ver contenedores activos

```bash
docker ps
```

## Ver logs de MySQL

```bash
docker logs mysql_container
```

## Ver logs de MongoDB

```bash
docker logs mongo_container
```

## Detener contenedores

```bash
docker compose down
```

---

# Persistencia de datos

La persistencia de datos fue implementada mediante volúmenes Docker:

* `mysql_data`
* `mongo_data`

Esto permite conservar la información almacenada aunque los contenedores sean eliminados o reiniciados.

---

# Resultado obtenido

Se logró levantar correctamente un entorno Docker Compose con dos bases de datos funcionando simultáneamente:

* MySQL accesible desde el puerto `3306`
* MongoDB accesible desde el puerto `27017`

Además, se implementó persistencia de datos y configuración mediante variables de entorno utilizando el archivo `.env`.

---

# Conclusión

Este trabajo permitió comprender el funcionamiento de Docker Compose para administrar múltiples contenedores, así como también la utilización de volúmenes y variables de entorno para crear entornos de desarrollo organizados, reutilizables y persistentes.
