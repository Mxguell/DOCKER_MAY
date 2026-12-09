
# Instalación de Jenkins con Docker

Despliegue de Jenkins en un contenedor y creación de un Pipeline de cuatro etapas.

## PASO 1. Descarga de la imagen de Jenkins

Descargamos la imagen de Jenkins LTS (versión estable con soporte a largo plazo):

```bash
docker pull jenkins/jenkins:lts
```

![][image1]

Comprobamos que la imagen se ha descargado correctamente:

```bash
docker images
```

![][image2]

## PASO 2. Creación del contenedor de Jenkins

Creamos y ejecutamos el contenedor de Jenkins mediante el siguiente comando:

```bash
docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home --restart unless-stopped jenkins/jenkins:lts
```

![][image3]

Con este comando, el contenedor se ejecuta en segundo plano (`-d`) y recibe el nombre `jenkins` (`--name`). Se publica el puerto 8080 para acceder a Jenkins desde el navegador y el puerto 50000 para la comunicación con los agentes.

El volumen `jenkins_home` permite conservar los datos aunque se elimine el contenedor. Por último, la opción `--restart unless-stopped` configura el reinicio automático del contenedor, salvo que se detenga manualmente.

Comprobamos que el contenedor está en ejecución:

```bash
docker ps
```

![][image4]

## PASO 3. Consulta de los logs y obtención de la contraseña inicial

Consultamos los registros de Jenkins para comprobar su estado:

```bash
docker logs jenkins
```

![][image5]

Obtenemos la contraseña inicial del administrador mediante el siguiente comando:

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

![][image6]

Copiamos la contraseña obtenida, ya que será necesaria durante el proceso de configuración inicial:

```text
2dcf158c5e88409db113997cbb7c294e
```

## PASO 4. Acceso y configuración inicial de Jenkins

Abrimos el navegador y accedemos a la siguiente dirección:

http://localhost:8080

![][image7]

A continuación, seguimos el asistente de configuración inicial:

1. Introducimos la contraseña obtenida anteriormente y pulsamos **Continue**.
2. Seleccionamos **Install suggested plugins** y esperamos a que finalice la instalación.

![][image8]

3. Creamos el usuario administrador.

![][image9]

4. Confirmamos la URL de Jenkins y pulsamos **Save and Finish**.
5. Finalmente, pulsamos **Start using Jenkins** para acceder al panel principal.

![][image10]

## PASO 5. Creación del Pipeline

Desde el panel principal de Jenkins, seguimos estos pasos:

1. Pulsamos **New Item**.
2. Introducimos el nombre `MiPrimerPipeline`.
3. Seleccionamos la opción **Pipeline**.
4. Pulsamos **OK**.

![][image11]

5. Nos desplazamos hasta la sección **Pipeline**.
6. En el apartado **Definition**, seleccionamos **Pipeline script**.

En el cuadro **Script**, introducimos el siguiente código:

```groovy
pipeline {
    agent any

    stages {

        stage('Inicio') {
            steps {
                echo 'Iniciando Pipeline'
            }
        }

        stage('Construccion') {
            steps {
                echo 'Construyendo proyecto'
            }
        }

        stage('Pruebas') {
            steps {
                echo 'Realizando pruebas'
            }
        }

        stage('Finalizacion') {
            steps {
                echo 'Pipeline finalizado correctamente'
            }
        }
    }
}
```

![][image12]

## PASO 6. Ejecución del Pipeline

Una vez configurado el proyecto, procedemos a ejecutar el Pipeline:

1. Pulsamos **Build Now**.
2. Esperamos a que finalice la ejecución.

![][image13]

3. Accedemos a la ejecución **#1**.
4. Seleccionamos **Console Output** para consultar los resultados.

![][image14]

Comprobamos que aparecen los siguientes mensajes en la consola:

```text
Iniciando Pipeline
Construyendo proyecto
Realizando pruebas
Pipeline finalizado correctamente
Finished: SUCCESS
```

**Comprobación 2: Pipeline ejecutado correctamente.**

![][image15]

## PASO 7. Comprobación de las etapas del Pipeline

Volvemos al proyecto en Jenkins y comprobamos que aparecen las cuatro etapas configuradas:

- Inicio
- Construcción
- Pruebas
- Finalización

Todas deben aparecer en verde, indicando que se han ejecutado correctamente.

**Comprobación 3: Las cuatro etapas del Pipeline se han ejecutado correctamente.**

![][image16]
