
# Tarea 6.2

### 1. Descarga de la imagen de Ubuntu

Descargamos la imagen de Ubuntu versión 26.04 mediante el siguiente comando:

```bash
docker pull ubuntu:26.04
```

![][image1]

### 2. Creación del contenedor

Creamos un contenedor a partir de la imagen descargada y le asignamos el nombre `actividad-a62`:

```bash
docker run -it --name actividad-a62 ubuntu:26.04
```

![][image2]

### 3. Actualización e instalación de paquetes

Actualizamos la lista de paquetes disponibles:

```bash
apt update -y
```

![][image3]

Instalamos Nano:

```bash
apt install -y nano
```

![][image4]

Instalamos Vim:

```bash
apt install -y vim
```

![][image5]

Instalamos Inetutils-tools:

```bash
apt install -y inetutils-tools
```

![][image6]

Instalamos Dnsutils:

```bash
apt install -y dnsutils
```

![][image7]

### 4. Creación del usuario y salida del contenedor

Creamos nuestro usuario y salimos del contenedor:

```bash
adduser mxguell
exit
```

### 5. Creación de la imagen mediante commit

Guardamos los cambios realizados en el contenedor mediante el siguiente comando:

```bash
docker commit actividad-a62 mxguell/a62
```

![][image8]

### 6. Publicación de la imagen en Docker Hub

Iniciamos sesión en Docker Hub:

```bash
docker login
```

![][image9]

Subimos la imagen al repositorio:

```bash
docker push mxguell/a62
```

![][image10]

### 7. Comprobación en Docker Hub

Comprobamos que la imagen se ha publicado correctamente en nuestro Docker Hub.

![][image11]


# Tarea 6.3

### 1. Creación de la carpeta a-63

Creamos la carpeta `a-63` para almacenar los archivos necesarios.

![][image12]

### 2. Creación del archivo Dockerfile

Creamos el archivo `Dockerfile` dentro de la carpeta correspondiente.

![][image13]

### 3. Configuración del Dockerfile

Añadimos el siguiente contenido al archivo Dockerfile:

![][image14]

### 4. Construcción y comprobación de la imagen

Construimos la imagen y le asignamos el nombre `mxguell/a63`:

```bash
docker build -t mxguell/a63 .
```

![][image15]

Comprobamos que la imagen se ha creado correctamente:

```bash
docker images
```

![][image16]

### 5. Ejecución del contenedor

Arrancamos el contenedor en segundo plano, asignándole el nombre `actividad-a63` y configurando la redirección del puerto 8080 al puerto 80:

```bash
docker run -d --name actividad-a63 -p 8080:80 mxguell/a63
```

![][image17]

### 6. Comprobación desde el navegador

Accedemos desde el navegador a la siguiente dirección:

http://localhost:8080

![][image18]

![][image19]

### 7. Publicación de la imagen en Docker Hub

Iniciamos sesión en Docker Hub:

```bash
docker login
```

![][image20]

Subimos la imagen al repositorio:

```bash
docker push mxguell/a63
```

![][image21]

### 8. Comprobación en Docker Hub

Comprobamos que la imagen se encuentra correctamente publicada en nuestro Docker Hub.

![][image22]

### 9. Descarga de las dos imágenes

Descargamos nuestras dos imágenes desde Docker Hub:

```bash
docker pull mxguell/a62:latest
```

![][image23]

```bash
docker pull mxguell/a63:latest
```

![][image24]

Comprobamos el estado de los contenedores:

```bash
docker ps
```

![][image25]

### 10. Ejecución y comprobación de a62

Ejecutamos un contenedor a partir de la imagen `mxguell/a62:latest`:

```bash
docker run --rm -it --name prueba-a62 mxguell/a62:latest
```

![][image26]

Comprobamos la versión de Nano:

```bash
nano --version
```

![][image27]

Comprobamos la versión de Vim:

```bash
vim --version
```

![][image28]

Comprobamos la resolución DNS mediante:

```bash
nslookup google.com
```

![][image29]

### 11. Ejecución y comprobación de a63

Ejecutamos un contenedor a partir de la imagen `mxguell/a63:latest`, exponiendo el servicio a través del puerto 8081:

```bash
docker run -d --name prueba-a63 -p 8081:80 mxguell/a63:latest
```

![][image30]

Accedemos a la página principal:

http://localhost:8081/index.html

![][image31]

Comprobamos la información de PHP:

http://localhost:8081/info.php

![][image32]


# Tarea 6.3

### 1. Creación del repositorio

Creamos el repositorio dentro del directorio correspondiente a nuestra tarea.

![][image33]

### 2. Inicialización del repositorio Git

Inicializamos el repositorio:

```bash
git init
```

![][image34]

### 3. Añadimos el Dockerfile

Incorporamos el archivo Dockerfile al área de preparación:

```bash
git add Dockerfile
```

![][image35]

### 4. Creación del primer commit

Registramos los cambios realizados:

```bash
git commit -m "Primer build A64"
```

![][image36]

Establecemos la rama principal con el nombre `main`:

```bash
git branch -M main
```

![][image37]

### 5. Conexión con el repositorio remoto

Vinculamos nuestro repositorio local con el repositorio remoto de GitHub:

```bash
git remote add origin https://github.com/Mxguell/DOCKER_MAY/tree/main/13-11-2026_TAREA%20MODULO%206/repo_actividad-a64
```

![][image38]

Subimos los cambios al repositorio remoto:

```bash
git push -u origin main
```

### 6. Comprobación desde GitHub

Comprobamos desde GitHub que el repositorio se ha creado correctamente y que nuestro Dockerfile se encuentra disponible.

![][image39]

### 7. Conexión entre Docker Hub y GitHub

Conectamos nuestra cuenta de Docker Hub con GitHub y creamos un repositorio.

![][image40]

![][image41]

### 8. Generación de un token

Generamos un token de acceso para establecer la conexión entre ambas plataformas.

![][image42]

Comprobamos que el token se ha generado correctamente:

![][image43]

### 9. Creación de un nuevo repositorio con el token

Creamos un nuevo repositorio utilizando el token generado.

![][image44]

### 10. Configuración de GitHub Actions

Modificamos el proyecto y creamos la estructura de directorios `.github/workflows`:

![][image45]

### 11. Ejecución de los tres builds

Realizamos los tres procesos de construcción (*builds*):

![][image46]

### 12. Actualización del repositorio

Añadimos nuevamente el archivo Dockerfile:

```bash
git add Dockerfile
```

Creamos un nuevo commit con los cambios corregidos:

```bash
git commit -m "Build 1 Corregido"
```

Subimos los cambios al repositorio remoto:

```bash
git push origin main
```

![][image47]

![][image48]

![][image49]

![][image50]

![][image51]
