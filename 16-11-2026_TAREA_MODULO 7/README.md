
# PRÁCTICA DE APLICACIONES WEB Y DOCKER-COMPOSE

Conjunto de prácticas utilizando Docker Compose. Cada práctica incrementa progresivamente su complejidad y se construye sobre la anterior, permitiendo comprender cómo se integran diferentes componentes dentro de una arquitectura web.

**Práctica 1:** Configuración de un servidor web sencillo utilizando Nginx.

**Práctica 2:** Ampliación de la práctica anterior mediante la incorporación de PHP.

**Práctica 3:** Incorporación de MySQL y conexión de PHP con la base de datos.

**Práctica 4:** Despliegue de WordPress con conexión a MySQL.

**Práctica 5:** Despliegue de Joomla utilizando la misma base de datos MySQL.

Cada práctica aumenta progresivamente en complejidad y proporciona una comprensión práctica del funcionamiento de los servidores web, las bases de datos y las aplicaciones web en un entorno de contenedores.

**Estructura de carpetas:**

```text
── docker-compose.yml
── html
    └── index.html
```

A continuación, se detallan los pasos que el alumnado debe seguir para realizar las prácticas propuestas, incluyendo la conexión a la base de datos y los comandos de Docker necesarios para acceder a los directorios del servidor web.

## Ejecución de los contenedores. Flujo de trabajo

Los siguientes pasos proporcionan una guía práctica para comprender el funcionamiento de Docker y la interacción entre las distintas tecnologías involucradas en el desarrollo y despliegue de aplicaciones web.

1. Iniciamos los contenedores mediante el siguiente comando:

   ```bash
   docker-compose up -d
   ```

2. Accedemos al contenedor PHP y verificamos que los archivos se encuentran en `/var/www/html`.

3. Revisamos el código del archivo PHP y comprobamos que la conexión con la base de datos está correctamente configurada.

4. Abrimos un navegador y accedemos a la siguiente dirección para visualizar el resultado:

   `http://localhost:8080/index.php`

5. Si necesitamos realizar consultas, accedemos al contenedor MySQL y ejecutamos los comandos SQL correspondientes.

## Práctica 1. Configuración de un servidor web Nginx

Comenzamos creando la estructura de carpetas necesaria para el proyecto:

![][image1]

![][image2]

**Contenido de docker-compose.yml:**

![][image3]

**Contenido de index.html:**

![][image4]

Ejecutamos los contenedores:

```bash
docker-compose up -d
```

![][image5]

Comprobamos el funcionamiento del servidor web desde el navegador accediendo a:

`http://localhost:8080`

![][image6]

## Práctica 2. Incorporación de PHP al servidor web

A continuación, ampliamos la configuración anterior incorporando PHP al servidor web.

Comenzamos creando la estructura de carpetas correspondiente:

![][image7]

**Contenido de docker-compose.yml:**

![][image8]

**Contenido de nginx/default.conf:**

![][image9]

**Contenido de index.php:**

![][image10]

Ejecutamos los contenedores:

```bash
docker-compose up -d
```

![][image11]

Comprobamos el funcionamiento de PHP desde el navegador accediendo a:

`http://localhost:8080/index.php`

![][image12]

Verificamos la versión de PHP desde el interior del contenedor:

```bash
docker exec -it servidor_php bash
php -v
```

![][image13]

## Práctica 3. Incorporación de MySQL y conexión con PHP

En esta tercera práctica incorporamos MySQL y configuramos la conexión entre PHP y la base de datos.

**Estructura de carpetas:**

![][image14]

**Contenido de docker-compose.yml:**

![][image15]

**Contenido de Dockerfile:**

![][image16]

**Contenido de nginx/default.conf:**

![][image17]

**Contenido de index.php:**

![][image18]

Ejecutamos y construimos los contenedores:

```bash
docker-compose up -d --build
```

![][image19]

Accedemos al contenedor de MySQL para iniciar sesión en la base de datos:

```bash
docker exec -it servidor_mysql bash
mysql -u root -p
```

![][image20]

Comprobamos el funcionamiento de la conexión desde el navegador accediendo a:

`http://localhost:8080/index.php`

![][image21]

## Práctica 4. Despliegue de WordPress con MySQL

Continuamos con el despliegue de WordPress utilizando MySQL como sistema gestor de bases de datos.

**Estructura de carpetas:**

![][image22]

**Contenido:**

![][image23]

Iniciamos los contenedores:

```bash
docker-compose up -d
```

![][image24]

Comprobamos el funcionamiento desde el navegador:

![][image25]

![][image26]

Verificamos la conexión con MySQL accediendo al contenedor correspondiente:

```bash
docker exec -it wordpress_mysql bash
```

![][image27]

## Práctica 5. Despliegue de Joomla utilizando la misma base de datos MySQL

Por último, desplegamos Joomla utilizando la misma instancia de MySQL empleada en la práctica anterior.

**Estructura de carpetas (trabajamos sobre la anterior):**

![][image28]

Accedemos al contenedor de MySQL:

```bash
docker exec -it wordpress_mysql bash
```

![][image29]

Creamos una base de datos independiente y un usuario específico para Joomla mediante las siguientes instrucciones SQL:

```sql
CREATE DATABASE joomla_db;
CREATE USER 'joomla_user'@'%' IDENTIFIED BY 'joomla123';
```

![][image30]

Comprobamos que la nueva base de datos se ha creado correctamente:

![][image31]

Salimos del contenedor y modificamos el archivo `docker-compose.yml` para incorporar la configuración de Joomla:

![][image32]

Ejecutamos los contenedores:

```bash
docker-compose up -d
```

![][image33]

Comprobamos el funcionamiento de Joomla desde el navegador accediendo a:

`http://localhost:8081`

![][image34]

Finalmente, comprobamos que WordPress y Joomla funcionan simultáneamente:

![][image35]

![][image36]
