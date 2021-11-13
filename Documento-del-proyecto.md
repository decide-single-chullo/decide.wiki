El documento del proyecto debe ser un documento que sintetice los aspectos del proyecto elegido para su desarrollo con respecto a los temas vistos en clases.

Debe tener claramente identificados los nombres y apellidos de cada componente, grupo al que pertenecen (1, 2, o 3 mañana o tarde), curso académico, nombre del proyecto (seguir la política de nombres). Use este modelo de portada para el documento del proyecto y alójelo en su repositorio o en una página del wiki de la asignatura.

Debe ser un documento elaborado en formato [wiki].

Debe ser un documento presentado de manera profesional guardando la forma en los estilos y contenidos y con el máximo nivel de rigor académico y profesional.

Este curso se recomienda que el documento se aloje o bien en el wiki de la asignatura o bien en el repositorio del proyecto usando para ello el lenguaje de markdown que ofrece github.

Tenga en cuenta los siguientes comentarios generales:

* Siempre diferencie claramente las secciones y subsecciones y para ello use etiquetas de encabezado como las que se disponen en los lenguajes tipo markdown

## **1. Resumen ejecutivo (800 palabras aproximadamente)**
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

### **1.1 Indicadores del proyecto**
_(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)_

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| Apellidos, nombre | HH | XX | Y | Z | I | Descripción breve |
| Apellidos, nombre | HH | XX | Y | Z | I | Descripción breve |
| Apellidos, nombre | HH | XX | Y | Z | I | Descripción breve |
| Apellidos, nombre | HH | XX | Y | Z | I | Descripción breve |
| Apellidos, nombre | HH | XX | Y | Z | I | Descripción breve |
| Apellidos, nombre | HH | XX | Y | Z | I | Descripción breve |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### **1.2 Integración con otros equipos**
Al tratarse de un proyecto de tipo 'single', no procede.

## **2. Descripción del sistema (1.500 palabras aproximadamente)**
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## **3. Visión global del proceso de desarrollo (1.500 palabras aproximadamente)**
En esta sección se explicarán los procesos que se han seguido durante el desarrollo del proyecto.

La herramienta de gestión principal del proyecto será Github. Al tratarse se un proyecto single tendremos un repositorio general como grupo.

Durante el desarrollo, existen distintas fases y metodologías a seguir (como hacer eventos que se repiten a lo largo del desarrollo):

* Reuniones: Principalmente sesiones online a través de discord. Se repartirán las tareas, atenderán los ruegos y peticiones de los miembros y se trataran temas referentes al proyecto.

* Issues: Se crearán en Github y cada una corresponderá a un incremento del sistema. Es muy importante cumplimentar toda la información requerida de cada issue:
   * Título: nombre de la tarea (si es una incidencia comenzará por incidencia)
   * Personas asignadas
   * Etiquetas: una definirá el tipo de issue (feature, configuration, documentation, deployment...) y otra etiqueta para la prioridad. Se usará la etiqueta bug en caso de que se corresponda con un bug a fixear (la issue empezará por Fallo....)
   * Proyecto

  Las issues pasarán por el sistema habitual de estados, desde su creación en "To Do", pasando por "In progress", hasta llegar a "Done", donde será * * 
  revisada antes de ser cerrada. Si una issue está en "Done" y se detecta algún error, volverá a "In progress".

* Política de ramas: Utilizaremos el sistema que conocemos bien llamado GitFlow. Con esta metodología, crearemos una rama "develop" a partir de "master". La rama master contendrá las versiones mayores y principales del proyecto, lista para entregables. Para trabajar en incrementos se utilizará una rama "feature" a partir de "develop" y cuando esté finializada se incorporará de nuevo a "develop". Siempre que haya que solucionar algun bug se creará una rama "fix" a partir de "develop".

* Funcionalidades: se utilizará la rama correspondiente a dicha funcionalidad descrita en la issue. Para subir las nuevas funcionalidades, se utilizará la política de commits.

* Pull Request: Cada vez que una tarea esté lista para ser integrada en el proyecto, se hará una pull request con los cambios. Los nuevos cambios irán a la rama develop y será revisada por otra pareja para aceptarse o rechazarse.

* Travis: no procede por ahora

* Codacy: Se utilizará para realizar un análisis del código para buscar la máxima calidad y evitar posibles problemas de seguridad y bad smells.

* Heroku: Herramienta de despliegue de nuestra aplicación.

## **4. Entorno de desarrollo (800 palabras aproximadamente)**

Todos los miembros del equipo comparten entorno de desarrollo:

* Ubuntu 20.04 de forma nativa en sus ordenadores, utilizando ambos la versión 3.8.5 de Python y Visual Studio Code para programar.

A continuación, se exponen los pasos que se deben seguir para la instalación del sistema y desplegarlo en nuestra máquina local:

Para realizar estos pasos, es necesario tener instalado git, postgres, Python 3.6.9 y tener un archivo local_settings.py.

* Primero, para obtener el proyecto en nuestro equipo hacemos git clone https://github.com/decide-single-chullo/decide.git
* Luego, en la misma carpeta en la que tengamos el repositorio, hacemos python3 -m venv nombredelentorno para crear nuestro entorno virtual. Hacemos source nombredelentorno/bin/activate/ para abrir el entorno virtual.
* Dentro del entorno, hacemos cd decide y ejecutamos el comando pip install -r requirements.txt para tener las dependencias.
* Creamos nuestra base de datos en postgres con los siguientes comandos:
  * sudo su – postgres, para abrir postgres.
  * psql -c "create user decide with password 'complexpassword'", para crear nuestro usuario.
  * psql -c "create database decidedb owner decide", para crear la base de datos asociada a nuestro usuario.
  * exit, para salir de postgres.
* Ahora, haremos cd decide para entrar en la carpeta decide donde se encuentra el archivo manage.py y una vez dentro hacemos:
  * ./manage.py migrate, para realizar las migraciones necesarias a nuestra base de datos.
  * ./manage.py createsuperuser, que iniciará el proceso para crearnos un superusuario en la aplicación y poder acceder a la parte de administración de django. Rellenamos los campos que nos pide.
  * ./manage.py runserver para lanzar la aplicación, a la cual podremos acceder en http://localhost:8000, y ya tendríamos corriendo decide, solo haría falta ejecutar este comando cada vez que queramos arrancar la aplicación.

Por último, para el que solo quisiera desplegar decide en su máquina y no quiera tocar nada del código, puede optar por usar Docker y seguir los siguientes pasos:

* git clone https://github.com/decide-single-chullo/decide.git para obtener el proyecto.
* Luego, cd decide y entramos en la carpeta docker con cd Docker
* Por último, dentro de la carpeta hacemos docker-compose up


## **5. Gestión de incidencias**

Tras identificarse una incidencia, se añadirá al proyecto del repositorio de Github para que esté gestionada en el tablero Kanbam (columna "To Do" nada más crearse). Tras ser asignada a un miembro, este pasará a completar información sobre la misma y a moverla a la columna "In progress" en el momento en el que empiece a trabajar en ella. Cuando esté terminada y en la columna "Done", el revisor de la incidencia será el responsable de verificar que está resuelta, mergear los cambios y cerrar la issue. Si hubiera algún problema (como detectarse que no está resuelta correctamente), se volvería a mover a "In progress".

La incidencia tendrá un título corto y representativo, una persona asignada para solucionar la incidencia y otra para su revisión, una descripción detallada de lo que hay que hacer e información sobre la incidencia (relevante) y por último, etiqueta de tipo y prioridad.

Nuestro equipo ha distinguido los siguientes tipos:

* documentation
* bug
* feature
* configuration
* deployment
* high/medium/low priority


## **6. Gestión del código fuente**
d

### **6.1 Estructura de la organización**
f

### **6.2 Política de ramas**
f

### **6.3 Commits**
f

### **6.4 Pull requests**
f

## **7. Gestión de la construcción e integración continua**
d

## **8. Gestión de liberaciones, despliegue y entregas**
d

### Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
### Proceso definido para el despliegue
### Proceso definido para las entregas
### Política de nombrado e identificación de los entregables

## **Ejercicio de propuesta de cambio**
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## **Conclusiones y trabajo futuro**
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega