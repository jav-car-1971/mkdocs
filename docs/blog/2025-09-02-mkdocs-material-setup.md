---
title: "Guía completa para el setup de un sitio con MkDocs Material y GitHub Pages"
date: 2025-09-02
tags: ["mkdocs", "github", "ci/cd", "documentacion", "python"]
draft: false
---
## Introducción

Este documento sirve como una guía paso a paso para la configuración de un sitio de documentación y blog con **MkDocs Material**. El objetivo es mostrar cómo se puede crear un proyecto local, personalizarlo y prepararlo para ser publicado en la web.

### 1. Configuración Inicial del Proyecto

El primer paso es crear un entorno de trabajo aislado para evitar conflictos con otras dependencias de Python.

1.  **Crear la carpeta del proyecto:** Abrir la terminal en la carpeta que se va a usar para el proyecto.
2.  **Crear el entorno virtual:**
    ```bash
    python -m venv virtual_environment
    ```
3.  **Activar el entorno virtual (en Windows PowerShell):**
    ```bash
    virtual_environment\Scripts\activate
    ```

### 2. Instalación y Creación del Sitio

Con el entorno virtual activado, se procede a instalar MkDocs Material y a generar la estructura de archivos inicial.

1.  **Instalar MkDocs Material:**
    ```bash
    pip install mkdocs-material
    ```
2.  **Crear un nuevo proyecto en la carpeta actual:**
    ```bash
    mkdocs new .
    ```
3.  **Verificar el sitio localmente:**
    ```bash
    mkdocs serve
    ```
    Este comando levanta un servidor web local, generalmente en `http://127.0.0.1:8000`, que se actualiza automáticamente con cada cambio.

### 3. Personalización y Configuración

El archivo `mkdocs.yml` es el centro de toda la configuración. Se debe editar para definir el tema, la navegación y los plugins que se van a usar.

```yaml
site_name: Blog de Javi
site_author: Javier
site_description: 'Este es mi sitio de documentación y blog sobre desarrollo web, DevOps y tecnología.'

theme:
  name: material
  features:
    - navigation.tabs
    - navigation.sections
    - navigation.indexes
    - toc.integrate
    - content.code.copy
    - content.code.annotate
    - content.tabs.link
  palette:
    - scheme: default
      primary: light blue
      accent: indigo
      toggle:
        icon: material/toggle-switch
        name: Cambiar a modo oscuro
    - scheme: slate
      primary: black
      accent: blue
      toggle:
        icon: material/toggle-switch-off-outline
        name: Cambiar a modo claro
  font:
    text: Roboto
    code: Roboto Mono

plugins:
  - search
  - tags
  - blog:
      post_url_format: '{year}/{month}/{day}/{slug}'
      post_date_format: full

nav:
  - Inicio: index.md
  - Documentación:
      - 'Proyectos Docker': 'docker-proyectos.md'
      - 'Instalación en Linux': 'docker-instalacion-linux.md'
      - 'Despliegue a la Nube': 'docker-despliegue.md'
  - Blog: blog/
  - Acerca de: about.md

extra:
  social:
    - icon: fontawesome/brands/github
      link: [https://github.com/](https://github.com/)
    - icon: fontawesome/brands/twitter
      link: [https://twitter.com/](https://twitter.com/)
    - icon: fontawesome/brands/linkedin
      link: [https://www.linkedin.com/](https://www.linkedin.com/)

```
### 4. Creación de Contenido y Estructura
Para que la navegación funcione correctamente, se deben crear los archivos y carpetas que se definieron en el mkdocs.yml. La estructura correcta debe ser la siguiente:

mkdocs/
├── mkdocs.yml
├── virtual_environment/
├── .gitignore
└── docs/
    ├── blog/
    │   └── index.md
    ├── about.md
    ├── docker-despliegue.md
    ├── docker-instalacion-linux.md
    ├── docker-proyectos.md
    └── index.md

### 5. Preparación para la Publicación en GitHub
Finalmente, se prepara el proyecto para el control de versiones con Git y la publicación en GitHub Pages.

#### Crear el archivo .gitignore para no subir archivos innecesarios.    

```bash
virtual_environment/
.vscode/
site/
```
#### Inicializar Git:

```bash
git init

```
#### Hacer el primer commit:

```bash
git add .
git commit -m "Primer commit: Estructura inicial del sitio MkDocs"
```
#### Conectar y subir los archivos a GitHub: Se crea un repositorio en GitHub y se usa la URL para vincularlo y subir el código.

´´´bash
git remote add origin [https://github.com/tu-usuario/nombre-del-repositorio.git](https://github.com/tu-usuario/nombre-del-repositorio.git)
git push -u origin main
´´´
Al seguir estos pasos, se tendrá un sitio de documentación con una estructura sólida, listo para ser desplegado automáticamente con GitHub Actions.