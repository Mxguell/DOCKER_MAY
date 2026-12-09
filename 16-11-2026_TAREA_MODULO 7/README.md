# PRÁCTICA DE APLICACIONES WEB Y DOCKER-COMPOSE

## Práctica 1. Configuración de un servidor web Nginx

Comenzamos creando la estructura de carpetas necesaria para el proyecto:

![](IMAGENES/image1.png)

![](IMAGENES/image2.png)

**Contenido de docker-compose.yml:**

![](IMAGENES/image3.png)

**Contenido de index.html:**

![](IMAGENES/image4.png)

Ejecutamos los contenedores:

```bash
docker-compose up -d
```

![](IMAGENES/image5.png)

Comprobamos el funcionamiento del servidor web desde el navegador accediendo a:

`http://localhost:8080`

![](IMAGENES/image6.png)

## Práctica 2. Incorporación de PHP al servidor web

A continuación, ampliamos la configuración anterior incorporando PHP al servidor web.

Comenzamos creando la estructura de carpetas correspondiente:

![](IMAGENES/image7.png)

**Contenido de docker-compose.yml:**

![](IMAGENES/image8.png)

**Contenido de nginx/default.conf:**

![](IMAGENES/image9.png)

**Contenido de index.php:**

![](IMAGENES/image10.png)

Ejecutamos los contenedores:

```bash
docker-compose up -d
```

![](IMAGENES/image11.png)

Comprobamos el funcionamiento de PHP desde el navegador accediendo a:

`http://localhost:8080/index.php`

![](IMAGENES/image12.png)

Verificamos la versión de PHP desde el interior del contenedor:

```bash
docker exec -it servidor_php bash
php -v
```

![](IMAGENES/image13.png)

## Práctica 3. Incorporación de MySQL y conexión con PHP

En esta tercera práctica incorporamos MySQL y configuramos la conexión entre PHP y la base de datos.

**Estructura de carpetas:**

![](IMAGENES/image14.png)

**Contenido de docker-compose.yml:**

![](IMAGENES/image15.png)

**Contenido de Dockerfile:**

![](IMAGENES/image16.png)

**Contenido de nginx/default.conf:**

![](IMAGENES/image17.png)

**Contenido de index.php:**

![](IMAGENES/image18.png)

Ejecutamos y construimos los contenedores:

```bash
docker-compose up -d --build
```

![](IMAGENES/image19.png)

Accedemos al contenedor de MySQL para iniciar sesión en la base de datos:

```bash
docker exec -it servidor_mysql bash
mysql -u root -p
```

![](IMAGENES/image20.png)

Comprobamos el funcionamiento de la conexión desde el navegador accediendo a:

`http://localhost:8080/index.php`

![](IMAGENES/image21.png)

## Práctica 4. Despliegue de WordPress con MySQL

Continuamos con el despliegue de WordPress utilizando MySQL como sistema gestor de bases de datos.

**Estructura de carpetas:**

![](IMAGENES/image22.png)

**Contenido:**

![](IMAGENES/image23.png)

Iniciamos los contenedores:

```bash
docker-compose up -d
```

![](IMAGENES/image24.png)

Comprobamos el funcionamiento desde el navegador:

![](IMAGENES/image25.png)

![](IMAGENES/image26.png)

Verificamos la conexión con MySQL accediendo al contenedor correspondiente:

```bash
docker exec -it wordpress_mysql bash
```

![](IMAGENES/image27.png)

## Práctica 5. Despliegue de Joomla utilizando la misma base de datos MySQL

Por último, desplegamos Joomla utilizando la misma instancia de MySQL empleada en la práctica anterior.

**Estructura de carpetas (trabajamos sobre la anterior):**

![](IMAGENES/image28.png)

Accedemos al contenedor de MySQL:

```bash
docker exec -it wordpress_mysql bash
```

![](IMAGENES/image29.png)

Creamos una base de datos independiente y un usuario específico para Joomla mediante las siguientes instrucciones SQL:

```sql
CREATE DATABASE joomla_db;
CREATE USER 'joomla_user'@'%' IDENTIFIED BY 'joomla123';
```

![](IMAGENES/image30.png)

Comprobamos que la nueva base de datos se ha creado correctamente:

![](IMAGENES/image31.png)

Salimos del contenedor y modificamos el archivo `docker-compose.yml` para incorporar la configuración de Joomla:

![](IMAGENES/image32.png)

Ejecutamos los contenedores:

```bash
docker-compose up -d
```

![](IMAGENES/image33.png)

Comprobamos el funcionamiento de Joomla desde el navegador accediendo a:

`http://localhost:8081`

![](IMAGENES/image34.png)

Finalmente, comprobamos que WordPress y Joomla funcionan simultáneamente:

![](IMAGENES/image35.png)

![](IMAGENES/image36.png)
