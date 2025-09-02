# Proyectos con Docker para aprender y aplicar

En esta sección, se documentan proyectos para poner en práctica herramientas como Docker. [cite_start]Estos son algunos de los proyectos que se pueden implementar para aprender a usar contenedores. [cite: 3, 4]

## Proyectos de la Primera Lista

### 1. Blog dinámico con base de datos
Este proyecto consiste en implementar un blog donde los artículos se guardan en una base de datos. [cite_start]Cada servicio (la aplicación y la base de datos) corre en su propio contenedor. [cite: 42]
* [cite_start]**Tecnologías**: Docker, Git, un lenguaje de backend (como Python o Node.js), y una base de datos SQL (como PostgreSQL o MySQL). [cite: 40]
* [cite_start]**Objetivos**: Aprender a comunicar aplicaciones con bases de datos y usar Docker Compose para orquestar múltiples servicios. [cite: 41, 43]

### 2. API RESTful
Se trata de construir un servicio que solo maneja datos y se conecta a una base de datos. [cite_start]Es una excelente forma de entender la arquitectura de microservicios. [cite: 46]
* [cite_start]**Tecnologías**: Docker, Git, un framework de API (como Flask o Express.js), y una base de datos (MongoDB o PostgreSQL). [cite: 45]
* [cite_start]**Objetivos**: Modelar datos, manejar peticiones HTTP y exponer una API que otras aplicaciones puedan consumir. [cite: 47]

---

## Proyectos de DevOps y automatización

### 3. Servidor de CI/CD (Integración y Despliegue Continuo)
Con este proyecto se automatiza el ciclo de vida de una aplicación. [cite_start]Un servidor de CI/CD en un contenedor detecta cambios en tu repositorio, construye la aplicación, ejecuta pruebas y la despliega. [cite: 51]
* [cite_start]**Tecnologías**: Docker, Git, y un servidor de CI/CD como Jenkins o GitLab CI/CD. [cite: 50]
* [cite_start]**Objetivos**: Trabajar con la automatización del desarrollo y el despliegue. [cite: 52]

### 4. Servidor de monitoreo
[cite_start]Se utiliza para recolectar métricas de los contenedores (uso de CPU, memoria, etc.) y visualizarlas en una interfaz gráfica en tiempo real. [cite: 55]
* [cite_start]**Tecnologías**: Docker, Git, Prometheus y Grafana. [cite: 54]
* [cite_start]**Objetivos**: Identificar cuellos de botella y visualizar el rendimiento de tus propios contenedores. [cite: 56]