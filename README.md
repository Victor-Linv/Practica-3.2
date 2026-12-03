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

![Contenido archivo .env](img/Screenshot_1.png)

.env.example (Copia del .env con valores de ejemplo (sin contraseñas reales), para que quien clone el repositorio sepa qué variables crear.)

![Contenido archivo .env.example](img/Screenshot_2.png)

compose.yaml (Define los 4 servicios (mariadb, phpmyadmin, wordpress, https-portal), las redes y los volúmenes.)
![Contenido archivo compose.yaml](img/Screenshot_3.png)
![Contenido archivo compose.yaml](img/Screenshot_4.png)

## 5.Registro del dominio
Para esta práctica se necesita un nombre de dominio público que resuelva hacia lainstancia EC2. El proveedor recomendado en el enunciado (Freenom) ya no ofrece dominios gratuitos, por lo que se ha utilizado **No-IP**, un servicio de DNS dinámico que permite crear un hostname gratuito.

El hostname creado es: **`TU_HOSTNAME.ddns.net`**

Pasos realizados:

1. Crear una cuenta en [noip.com](https://www.noip.com).
2. Acceder a **Dynamic DNS → No-IP Hostnames** y pulsar **Create Hostname**.
3. Elegir el nombre del hostname y el dominio gratuito (`ddns.net`).
4. Dejar el tipo de registro en **DNS Host (A)**.
5. Introducir en **IPv4 Address** la dirección IP pública de la instancia EC2.
6. Guardar los cambios.

Al tratarse de un subdominio, no es necesario crear un registro adicional con `www`, con el registro A del hostname es suficiente.

### 5.1.Configuración del registro DNS

Se ha configurado un registro de tipo **A** que apunta a la IP pública de la instancia EC2 (`X.X.X.X`):

| Tipo | Hostname | Valor |
|---|---|---|
| A | `TU_HOSTNAME.ddns.net` | `X.X.X.X` |

Este hostname es el que se configura en la variable `DOMAIN` del archivo `.env`, y que HTTPS-PORTAL utiliza para solicitar el certificado a Let's Encrypt.

![Configuración del dominio](img/Screenshot_5.png)

### 5.2.Comprobación del dominio
Una vez que hayamos creado y configurado el dominio pondremos lo siguiente en la terminal y debería de salirnos lo que vemos por pantalla:

![Comprobación del dominio](img/Screenshot_6.png)

## 6.Instalación de Docker y Docker Compose
Ahora daremos paso a la istalación de Docker e instalar las dependencias con los siguientes comandos:

![Instalación de docker y docker compose](img/Screenshot_7.png)

Para comprobar que haya funcionado vamos a poner lo siguiente para ver las versiones instaladas:

![Verificación de versiones de docker y docker compose](img/Screenshot_8.png)


