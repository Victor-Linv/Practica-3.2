# Practica-3.2

## 1.Descripción del proyecto
En esta práctica se despliega un sitio WordPress en Amazon Web Services (AWS) usando contenedores Docker orquestados con Docker Compose. Los servicios son:
 - Wordpress
 - MariaDb
 - phpmyadmin
 - httpsportal

## 2.Requisitos previos
- Una instancia Ubuntu Server en AWS EC2
- Acceso SSH a la instancia.
- Un dominio
- Puertos 22,80 y 433 abiertos en el grupo de seguridad.
- Una IP pública.
- Apache instalado.
- PHP instalado.

## 3.Estructura del proyecto.
practica-3.2/
├── docker-compose.yml
├── .env
├── .env.example
├── README.md

## 4.Contenidos de los archivos.
.env (Contiene las variables reales, contraseñas de MySQL)

.env.example (Copia del .env con valores de ejemplo (sin contraseñas reales), para que quien clone el repositorio sepa qué variables crear.)

![Contenido archivo .env.example](img/Screenshot_2.png)

compose.yaml (Define los 4 servicios (mariadb, phpmyadmin, wordpress, https-portal), las redes y los volúmenes.)
![Contenido archivo compose.yaml](img/Screenshot_3.png)
![Contenido archivo compose.yaml](img/Screenshot_4.png)

## 5.Registro del dominio
Para esta práctica se necesita un nombre de dominio público que resuelva hacia lainstancia EC2. El proveedor recomendado en el enunciado (Freenom) ya no ofrece dominios gratuitos, por lo que se ha utilizado **No-IP**, un servicio de DNS dinámico que permite crear un hostname gratuito.

El hostname creado es: **`practica-daw.ddns.net`**

Pasos realizados:

1. Crear una cuenta en [noip.com](https://www.noip.com).
2. Acceder a **Dynamic DNS → No-IP Hostnames** y pulsar **Create Hostname**.
3. Elegir el nombre del hostname y el dominio gratuito (`ddns.net`).
4. Dejar el tipo de registro en **DNS Host (A)**.
5. Introducir en **IPv4 Address** la dirección IP pública de la instancia EC2.
6. Guardar los cambios.

Al tratarse de un subdominio, no es necesario crear un registro adicional con `www`, con el registro A del hostname es suficiente.

### 5.1.Configuración del registro DNS

Se ha configurado un registro de tipo **A** que apunta a la IP pública de la instancia EC2 (`54.144.18.19`):

| Tipo | Hostname | Valor |
|---|---|---|
| A | `practica-daw.ddns.net` | `54.144.18.19` |

Este hostname es el que se configura en la variable `DOMAIN` del archivo `.env`, y que HTTPS-PORTAL utiliza para solicitar el certificado a Let's Encrypt.

![Configuración del dominio](img/Screenshot_5.png)

### 5.2.Comprobación del dominio
Una vez que hayamos creado y configurado el dominio pondremos lo siguiente en la terminal y debería de salirnos lo que vemos por pantalla:

![Comprobación del dominio](img/Screenshot_6.png)

## 6.Instalación de Docker y Docker Compose
Ahora daremos paso a la istalación de Docker e instalar las dependencias con los siguientes comandos:

![Instalación de docker y docker compose](img/Screenshot_7.png)

Para comprobar que haya funcionado vamos a poner lo siguiente para ver las versiones instaladas:

```
docker --version
```

### 6.1. Configuración de Docker Compose
Para desplegar los servicios se ha creado el archivo docker-compose.yml.

Se utilizan las siguientes imágenes:

| Servicio | Imagen |
|---|---|
| WordPress | dhi.io/wordpress |
| MariaDB | dhi.io/mariadb |
| phpMyAdmin | dhi.io/phpmyadmin |
| HTTPS-portal | steveltn/https-portal |

Antes de utilizar estas imágenes es necesario autenticarse en el registro de Docker Hardened Images:

```bash
docker login dhi.io
```

![Login en docker](img/Screenshot_9.png)

## 6.2. Servicio MariaDB

MariaDB guarda la información de WordPress.

Usa la imagen `dhi.io/mariadb`, con la contraseña del usuario root definida mediante variables de entorno y un volumen persistente para no perder los datos.

Incluye un `healthcheck` que comprueba si MariaDB ya está lista para recibir conexiones.

## 6.3. Servicio WordPress

WordPress es la aplicación web que se publica a través del dominio.

Usa la imagen `dhi.io/wordpress` y se conecta a MariaDB con estas variables de entorno:

- WORDPRESS_DB_HOST
- WORDPRESS_DB_NAME
- WORDPRESS_DB_USER
- WORDPRESS_DB_PASSWORD

Sus archivos se guardan en un volumen persistente.

## 6.4. Servicio phpMyAdmin

phpMyAdmin permite gestionar la base de datos MariaDB desde el navegador.

Usa la imagen `dhi.io/phpmyadmin` y la variable PMA_HOST indica que el servidor de base de datos es el servicio MariaDB.

## 6.5. Servicio HTTPS-portal

HTTPS-portal permite acceder a WordPress de forma segura mediante HTTPS.

Usa la imagen `steveltn/https-portal` y está configurado con el dominio:

```
practica-daw.gotdns.ch
```

Publica los puertos 80 y 443 para aceptar conexiones HTTP y HTTPS.

La configuración personalizada de Nginx está en:

```
https-portal/site.ssl.conf.erb
``` 

## 6.6. Redes Docker

Se usan dos redes para organizar la comunicación entre los servicios:

`frontend-network`

Conecta los servicios relacionados con el acceso web:

- WordPress.
- phpMyAdmin.
- HTTPS-portal.

`backend-network`

Aísla el servicio MariaDB.

Así, MariaDB no tiene puertos publicados en el host y queda menos expuesta.

Los servicios que necesiten usar MariaDB deben estar también conectados a la red backend.

### 6.7. Volúmenes persistentes

Se han definido volúmenes Docker para conservar los datos aunque los contenedores se detengan o se eliminen.

Los volúmenes utilizados son:

- `mariadb_data`: almacena los datos de MariaDB.
- `wordpress_data`: almacena los archivos de WordPress.
- `phpmyadmin_data`: almacena los archivos de phpMyAdmin.
- `https_portal_data`: almacena los datos de HTTPS-portal.

## 7. Configuración de las variables de entorno

Se ha creado un archivo `.env` para almacenar las variables de configuración de los servicios.

Las variables utilizadas son:

```dotenv
MARIADB_ROOT_PASSWORD="""""""
MARIADB_DATABASE=wordpress
MARIADB_USER=wordpress_user
MARIADB_PASSWORD="""""""

WORDPRESS_DB_HOST=mariadb
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wordpress_user
WORDPRESS_DB_PASSWORD="""""""

PMA_HOST=mariadb

DOMAIN=practica-daw.ddns.net
```

Las contraseñas se han ocultado para evitar publicar información sensible.

## 8. Despliegue de los contenedores

Una vez configurado el archivo Docker Compose, se descargan las imágenes necesarias:

```bash
docker compose pull
```

![Descargar imagenes](img/Screenshot_10.png)

Para iniciar todos los servicios se utiliza:

```bash
docker compose up -d
```

![Iniciar los servicios](img/Screenshot_11.png)

Para comprobar el estado de los contenedores:

```bash
docker compose ps
```

![Comprobar el estado de los contenedores](img/Screenshot_12.png)

Para consultar los registros de los servicios:

```bash
docker compose logs
```

![Comprobar el estado de los contenedores](img/Screenshot_13.png)

Y para detener todos los servicios:

```bash
docker compose down
```

![Detener los servicios](img/Screenshot_14.png)

## 9. Comprobación de los servicios

### 9.1. Comprobación de MariaDB

Se comprueba que el contenedor MariaDB se encuentra funcionando correctamente y que la base de datos WordPress está creada.

Para acceder a MariaDB se utiliza:

```bash
docker compose exec mariadb mariadb -uroot -p
```

![Comprobar mariadb](img/Screenshot_15.png)

Una vez dentro, se puede comprobar la existencia de las bases de datos mediante:

```sql
SHOW DATABASES;
```

![Tablas](img/Screenshot_16.png)

## 9.2. Comprobación phpMyAdmin
Se comprueba el acceso a phpMyAdmin desde el navegador y su conexión con el servidor MariaDB.

![Camptura phoMyAdmin](img/Screenshot_18.png)

![Camptura phoMyAdmin](img/Screenshot_19.png)

## 9.2. Comprobación Wordpress
Se comprueba que WordPress puede conectarse a MariaDB y mostrar su página web.
![Camptura phoMyAdmin](img/Screenshot_17.png)

![Camptura phoMyAdmin](img/Screenshot_20.png)

