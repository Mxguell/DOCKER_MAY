## **8.2. Tarea: Habilitar protección para imágenes sin firmar**

### **1. Descargar una imagen desde Docker Hub**

Comenzamos descargando la imagen `testinf/holamundohtml` desde Docker Hub utilizando el siguiente comando:

docker pull testinf/holamundohtml

![](IMAGENES/img1.png)

### **2. Borrar la imagen descargada**

Borramos la imagen para poder realizar nuevamente la descarga:

docker rmi testinf/holamundohtml

![](IMAGENES/img2.png)

### **3. Activar Docker Content Trust**

Activamos la protección de Docker Content Trust mediante la variable de entorno `DOCKER_CONTENT_TRUST`, para que Docker compruebe las firmas de las imágenes:

set DOCKER_CONTENT_TRUST=1

![](IMAGENES/img3.png)

### **4. Intentar descargar nuevamente la imagen**

Intentamos descargar de nuevo la imagen para comprobar que Docker impide descargar imágenes que no están firmadas:

docker pull testinf/holamundohtml

![](IMAGENES/img4.png)

### **5. Forzar la descarga de una imagen sin firmar**

Por último, forzamos la descarga utilizando el parámetro `--disable-content-trust`, que permite descargar la imagen sin comprobar su firma:

docker pull --disable-content-trust testinf/holamundohtml

![](IMAGENES/img5.png)

Comprobamos que la imagen se ha descargado:

docker images

![](IMAGENES/img6.png)

---

## **8.3. Tarea: Habilitar protección para imágenes sin firmar**

### **1. Comprobar que tenemos la imagen creada**

Comprobamos que nuestra imagen Docker está disponible localmente:

docker images

![](IMAGENES/img7.png)

### **2. Iniciar sesión en Docker Hub**

Iniciamos sesión en nuestra cuenta de Docker Hub:

docker login

![](IMAGENES/img8.png)

### **3. Subir la imagen a Docker Hub**

Publicamos nuestra imagen:

docker push mxguell/a62:latest

![](IMAGENES/img9.png)

### **4.1. Obtener el digest SHA256 de la imagen**

Para firmar correctamente la imagen, utilizaremos su digest SHA256 en lugar de depender únicamente de la etiqueta `latest`.

Ejecutamos:

docker inspect --format="{{index .RepoDigests 0}}" mxguell/a62:latest

![](IMAGENES/img10.png)

### **4.2. Firmar la imagen con Notation**

Firmamos nuestra imagen utilizando el certificado del firmante `mxguell`, generado anteriormente:

notation sign docker.io/mxguell/a62@sha256:c2183c30daf4149517a228fc4a867f6575e703a68d2ae91dc465607b1a9e4dbf

![](IMAGENES/img11.png)

### **4.3. Crear el JSON de confianza**

Creamos el archivo de política de confianza:

notepad .notation\trustpolicy.json

![](IMAGENES/img12.png)

Importamos la política en Notation:

notation policy import .notation\trustpolicy.json

### **4.4. Verificar la firma de nuestra imagen**

Una vez realizada la firma e importada la política de confianza, comprobamos que se ha generado correctamente:

notation verify docker.io/mxguell/a62@sha256:c2183c30daf4149517a228fc4a867f6575e703a68d2ae91dc465607b1a9e4dbf

![](IMAGENES/img13.png)

### **4.5. Consultar los certificados del firmante**

Consultamos los certificados de confianza:

notation cert list --type ca

![](IMAGENES/img14.png)
