### **1. Instalar Notation en Windows**

Abrimos PowerShell e instalamos Notation mediante WinGet:

winget install Notation.Notation

![](IMAGENES/img1.png)

Comprobamos que se ha instalado correctamente:

notation version

![](IMAGENES/img2.png)

### **2. Generar el certificado del firmante mxguell**

Vamos a crear el certificado que utilizaremos para firmar nuestra imagen.

Creamos una carpeta para almacenar los certificados:

mkdir $HOME.notation

cd $HOME.notation

![](IMAGENES/img3.png)

Generamos el certificado de prueba con el nombre mxguell:

notation cert generate-test --default "mxguell"

![](IMAGENES/img4.png)

### **3. Subir la imagen a Docker Hub**

Publicamos la imagen:

docker push mxguell/a62:latest

![](IMAGENES/img5.png)

### **4. Obtener el digest SHA256 de la imagen**

Para firmar correctamente la imagen, utilizaremos su digest SHA256 en lugar de depender únicamente de la etiqueta latest.

Ejecutamos:

docker inspect --format="{{index .RepoDigests 0}}" mxguell/a62:latest

![](IMAGENES/img6.png)

### **5. Firmar la imagen con Notation**

Firmamos nuestra imagen utilizando el certificado del firmante mxguell:

notation sign docker.io/mxguell/a62@sha256:c2183c30daf4149517a228fc4a867f6575e703a68d2ae91dc465607b1a9e4dbf

![](IMAGENES/img7.png)

### **6. Creamos JSON de confianza**

Creamos el archivo de política de confianza:

notepad .notation\trustpolicy.json

![](IMAGENES/img8.png)

Importamos la política en Notation:

notation policy import .notation\trustpolicy.json

### **7. Verificar la firma de nuestra imagen**

Una vez realizada la firma, comprobamos que se ha generado correctamente:

notation verify docker.io/mxguell/a62@sha256:c2183c30daf4149517a228fc4a867f6575e703a68d2ae91dc465607b1a9e4dbf

![](IMAGENES/img9.png)

### **8. Consultar los certificados del firmante**

Consultamos los certificados de confianza:

notation cert list --type ca

![](IMAGENES/img10.png)
