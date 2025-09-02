# Preparación de la Aplicación para la Nube

[cite_start]El objetivo de esta etapa es dejar la aplicación Dockerizada lista para ser alojada en Internet. [cite: 20]

## Proceso de Preparación

1.  [cite_start]**Acceso a Docker Hub**: Se inició sesión en Docker Hub para subir y compartir las imágenes de Docker. [cite: 22]
2.  [cite_start]**Etiquetado de la Imagen**: Se etiquetó la imagen local con el formato `[USUARIO]/[NOMBRE]:[VERSION]` para prepararla para la subida. [cite: 23, 29]
3.  [cite_start]**Subida de la Imagen**: La imagen de la aplicación es subida al repositorio de Docker Hub. [cite: 24, 30]

[cite_start]Una vez subida, la imagen queda lista para ser ejecutada en la nube y accesible desde cualquier lugar. [cite: 25]

## Comandos Clave

* [cite_start]`sudo docker login`: Para autenticarse en Docker Hub. [cite: 27]
* [cite_start]`sudo docker tag [ID_IMAGEN] [USUARIO]/[NOMBRE]:[VERSION]`: Para etiquetar la imagen. [cite: 29]
* [cite_start]`sudo docker push [USUARIO]/[NOMBRE]:[VERSION]`: Para subir la imagen. [cite: 30]

## Siguiente Paso: Despliegue en la Nube

[cite_start]El siguiente paso es tomar la imagen de Docker Hub y hacerla correr en un servidor en la nube, eligiendo una plataforma de alojamiento como Google Cloud Run, AWS o Azure. [cite: 32, 33] [cite_start]Este es el paso final para que la aplicación sea pública. [cite: 34]