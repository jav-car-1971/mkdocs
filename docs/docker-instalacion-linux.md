# Instalación de Docker en Linux ArduinOS

Este documento detalla los problemas de instalación de Docker en el entorno de desarrollo con Linux ArduinOS y las soluciones aplicadas.

## Problema de Instalación

[cite_start]El entorno original presentaba un problema con los comandos estándar de instalación (`apt`), ya que la versión del sistema operativo (`plucky`) no tenía un repositorio oficial de Docker. [cite: 153, 154]

## Solución Aplicada

[cite_start]Se optó por una instalación manual: se descargaron directamente los archivos binarios de Docker (`docker.tgz`) y se instalaron en el sistema. [cite: 155]

## Resolución de Problemas de Permisos

[cite_start]Una vez instalado, Docker no se podía usar sin `sudo` debido a que el usuario no pertenecía al grupo `docker`. [cite: 156, 157]
* [cite_start]**Solución**: Se creó el grupo `docker` y se agregó el usuario a dicho grupo. [cite: 158]

## Verificación Final

[cite_start]Con todos los problemas resueltos, se ejecutó el comando `docker run hello-world`, el cual funcionó correctamente y confirmó que Docker estaba operativo. [cite: 159]