**Tarea 6.2**  
**1\. Descargamos la imagen Ubuntu**   
**docker pull ubuntu:26.04**  
**![][image1]**  
**2\. Creamos el contenedor:**  
**docker run \-it \--name actividad-a62 ubuntu:26.04**  
**![][image2]**  
**3\. Actualizamos e instalamos los paquetes**  
**apt update \-y**  
**![][image3]**  
**apt install \-y nano**  
**![][image4]**  
**apt install \-y vim**  
**![][image5]**  
**apt install \-y inetutils-tools**  
**![][image6]**

**apt install \-y dnsutils**  
**![][image7]**  
**4\. Creo mi usuario y salgo**  
**adduser mxguell**  
**exit**  
**5\. Hacemos el commit de la imagen**  
**docker commit actividad-a62 mxguell/a62**  
**![][image8]**  
**6\. La subimos a docker hub**  
**docker login**  
**![][image9]**  
**docker push mxguell/a62**  
**![][image10]**  
**7\. Lo vemos desde nuestro docker hub**  
**![][image11]**

**Tarea 6.3**  
**1\. Creamos la carpeta a-63**  
**![][image12]**  
**2\. Creamos el fichero Dockerfile**   
**![][image13]**  
**3\. Añadimos:**  
**![][image14]**

**4\. Construimos la imagen y comprobamos que se ha creado:**  
**docker build \-t mxguell/a63 .**  
**![][image15]**  
**docker images**  
**![][image16]**  
**5\. Arrancamos el contenedor:**  
**docker run \-d \--name actividad-a63 \-p 8080:80 mxguell/a63**  
**![][image17]**  
**6\. Comprobamos desde el navegador:**  
**http\://localhost:8080**   
**![][image18]**  
**![][image19]**  
**7\. Subimos la imagen a Docker Hub**  
**docker login**  
**![][image20]**  
**docker push mxguell/a63**  
**![][image21]**  
**8\. Lo vemos desde Docker Hub**  
**![][image22]**

**9\. Comprobamos a descargar nuestras dos imágenes**   
**docker pull mxguell/a62:latest**  
**![][image23]**  
**docker pull mxguell/a63:latest**  
**![][image24]**  
**docker ps**  
**![][image25]**  
**10\. Ejecutamos y comprobamos a62**  
**docker run \--rm \-it \--name prueba-a62 mxguell/a62:latest**  
**![][image26]**  
**nano \--version**  
**![][image27]**  
**vim \--version**  
**![][image28]**

**nslookup google.com**  
**![][image29]**  
**10\. Ejecutamos y comprobamos a63**  
**docker run \-d \--name prueba-a63 \-p 8081:80 mxguell/a63:latest**  
**![][image30]**  
**Página principal: http\://localhost:8081 /index.html**  
**![][image31]**  
**Información PHP: http\://localhost:8081/info.php**   
**![][image32]**

**Tarea 6.3**  
**Creamos el repositorio dentro del de nuestra tarea:**  
**![][image33]**  
**Vamos a subir nuestro Dockerfile:**  
**git init**  
**![][image34]**  
**git add Dockerfile**  
**![][image35]**  
**git commit \-m "Primer build A64"**  
**![][image36]**  
**git branch \-M main**  
**![][image37]**

**Conectamos a nuestro repositorio:**  
**git remote add originhttps://github.com/Mxguell/DOCKER\_MAY/tree/main/13-11-2026\_TAREA%20MODULO%206/repo\_actividad-a64**  
**![][image38]**  
**git push \-u origin main**  
**Vemos ahora desde github:**  
**![][image39]**  
**Ahora vamos a conectar nuestro Docker Hub a GitHub y creamos un repositorio:**  
**![][image40]**  
**![][image41]**  
**Generamos un token:**  
**![][image42]**  
**Lo vemos generado:**  
**![][image43]**  
**Creamos un nuevo repositorio con este token:**  
**![][image44]**  
**Modificamos y creamos .github/workflows:![][image45]**  
**Hacemos los tres builds:**  
**![][image46]**

**git add Dockerfile**  
**git commit \-m "Build 1 Corregido"**  
**git push origin main**  
**![][image47]**  
**![][image48]**  
**![][image49]**  
**![][image50]**  
**![][image51]**
