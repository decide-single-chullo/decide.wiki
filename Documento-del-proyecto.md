## **1. Resumen ejecutivo**
Nuestro objetivo como proyecto _Single_ era mejorar e implementar nuevas funcionalidades al sistema de voto electrónico _Decide_, que es un proyecto de origen educativo, utilizando el _framework_ de desarrollo web _Django_ basado en _Python_; siguiendo prácticas de integración continua, de gestión de incidencias y de gestión de código fuente.

Nuestro grupo, al ser de proyecto tipo _Single_, se ha centrado en seguir las directrices de la guía de la _Wiki_ de la asignatura para saber como afrontar los incrementos y la gestión general. Las funcionalidades que hemos añadido en nuestros incrementos se verán con más detalle en la descripción del sistema.

Las herramientas que hemos utilizado son: para la integración continua _GitHub Actions_, para calidad del código _Codacy_, para el despligue _Heroku_, para el repositorio de código y la organización de tareas _GitHub_, y para la medición de los tiempos dedicados a cada tarea _Clockify_.
En general son las herramientas proporcionadas por la asignatura, el uso de estas y sus distintas gestiones se tratan más a fondo en el resto de la _Wiki_. 

### **1.1 Indicadores del proyecto**

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| Baños González, Alejandro ***<sub>1</sub>** | 59 | 22 | 834 | 6 | 17 | _API_ censo y mensaje emergente tras recuento de votos |
| Bueno Gómez, Manuel | 62 | 31 ***<sub>2</sub>** | 462 | 8 | 25 | Votación con varias preguntas |
| González Boza, Enrique| 44 | 19 | 218 | 9 | 16 | Nombre votación único, descripción pregunta único y autenticación por _email_ |
| Martín Sánchez, José | 43 | 11 | 150 | 6 | 6 | Mostrar estadísticas de la votación |
| Muñoz Navarro, Juan Luis | 42 | 18 | 213 | 6 | 15 | Enviar _email_ con el recuento |
| Santos Ortiz, Pablo | 45 | 23 | 925 | 6 | 14 | Importación del censo en formato _.csv_ |

***

**ACLARACIONES:**
* ***<sub>1</sub>** Alejandro Baños González ha realizado _commits_ desde dos distintos perfiles (alejandro y alebangon), ya que ha usado tanto la consola como una interfaz de _git_. Se le han sumado los _commits_ a [alebangon](https://github.com/alebangon) (ver git log --oneline)
* ***<sub>2</sub>** Manuel Bueno Gómez tiene varios _commits_ de más respecto a los compañeros debido a _mergeos_ de _develop_ a las ramas necesarias, arreglos de incidencias previos a la entrega del M3 (_Heroku_) y de sus tareas del M2 (_bugfixes_)


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Commits**: todos los _commits_ hechos por miembros del equipo, sin contar los _commits_ previos a nuestro _fork_.
* **LoC** (líneas de código): todas las líneas insertadas por cada miembro del equipo indivualmente y no las que ya existían.
* **Test**: todos los test añadidos al proyecto por cada miembro del equipo individualmente.
* **Issues**: todas las _issues_ asignadas por miembro del equipo, incluyendo en las que participa como revisor y las de documentación.
* **Incremento**: principal/es incremento/s funcional/es del que se ha/hayan hecho cargo cada miembro del equipo del proyecto.

### **1.2 Integración con otros equipos**
Al tratarse de un proyecto de tipo _Single_, no procede.

## **2. Descripción del sistema**
Decide es un sistema de votación electrónica, es decir, que mediante el uso de un dispositivo como un ordenador permite realizar votaciones tanto a través de Internet como de forma presencial, en este caso orientado al uso educativo. Utiliza un sistema de votación con voto secreto y seguro criptográficamente, además se presenta como un sistema modular y extensible, es decir, está dividido en módulos. Uno de los puntos a favor en la utilización de decide es que es un proyecto de software libre y público, el código base se puede encontrar en el [repositorio](https://github.com/wadobo/decide).

Decide es una aplicación web _Python_ que hace uso del framework _Django_, está implementado utilizando el estilo arquitectónico _Modelo-Vista-Controlador(MVC)_.
Para la integración continua hemos utilizado la herramienta _Github Actions_ desde la rama _develop-workflows_, para el despliegue en _Heroku_ hemos utilizado la rama _develop_heroku_ y para el empaquetado como contenedor _Docker_ desde la rama _develop-docker_.

Este sistema lo componen 8 módulos independientes, por lo que se puede distribuir la carga en diferentes máquinas y es más sencillo a la hora de abordar las tareas, además, entre ellos no tienen dependencia de lenguaje, aunque están conectados entre sí mediante el uso de _API(requests)_.

![imagen](https://user-images.githubusercontent.com/73030705/148677734-951cab5e-7330-4e2e-9ebf-3c08f8fb16c6.png)

En este gráfico se puede observar la distribución de los módulos. A continuación vamos a explicar la funcionalidad de cada uno de estos:

* **Authentication (Autenticación)**: Permite autenticar a los votantes y asegurar que no se vota más de una vez o de que solo se vota en las votaciones para las que se está asignado. 
* **Census (Censo)**: Es el grupo de personas que pueden votar en una votación. Es importante para controlar el voto único y que ningún votante vota en donde no debe votar. 
* **Voting (Votación)**: Es el módulo central de la aplicación, todos o casi todos los módulos están relacionados con él, Se encarga de definir las preguntas de una votación con sus respectivas opciones y configuraciones.
* **Booth (Cabina de votación)**: La interfaz para llevar a cabo una votación.
* **Store (Almacenamiento)**: La función de este es almacenar los votos cifrados en una base de datos donde se crea la relación entre votante y voto para poder controlar, sin saber qué se ha votado, quién ha votado y quién no.
* **Mixnet (Recuento)**: Se encarga de la parte criptográfica de la votación, genera claves compartidas para poder cifrar los votos. Es el proceso se separan votante y voto de forma que cuando se obtengan todos los votos no se sepa quién votó qué.
* **Postproc (Post-procesado)**: Después de realizar el recuento se obtiene una lista de números que debe traducirse en una lista al resultado de la votación. También se encarga de aplicar otras reglas a los resultados.
* **Visualizer (Visualización)**: Es el que se encarga de mostrar los datos obtenidos de forma entendible en una tabla, también se encarga de generar las diferentes salidas de los resultados y mostrar el estado de la votación.

Toda esta información sobre el sistema Decide ha sido obtenida de la siguiente [fuente](https://github.com/EGCETSII/decide/blob/master/doc/subsistemas.md).

Una vez explicado de forma general cada uno de los módulos que componen Decide, procedemos a explicar los diferentes cambios e incrementos de funcionalidad implementados:

* **Mostrar información relevante en tiempo real**: se muestra en la vista de _visualizer_ la información porcentaje de censo y número total de votos.
* **Implementar llamada _API_ del Censo**: Al crear una votación, se llama a la _API_ del censo para incluir automáticamente en el censo el _ID_ de todos los superusuarios y el _ID_ de la votación.
* **Implementar impedir la creación de diferentes preguntas con la misma descripción**: Al crear una pregunta para las distintas votaciones no puede tener la misma descripción que otra pregunta ya almacenada en el sistema.
* **Implementar impedir la creación de dos o más votaciones con el mismo nombre**: Al crear una votación no puede tener el mismo nombre que otra votación ya almacenada en el sistema.
* **Implementar que una votación pueda ser creada con más de una pregunta**: Al crear una votación se pueden añadir más de una pregunta, también se ha impedido que se editen y se borren preguntas que pertenezcan a una votación en curso o finalizada.
* **Implementar enviar un _email_ cuando se haga un recuento con el resultado**: Al hacer un _tally_ de una votación terminada se envía el recuento de esta al email del administrador que la realiza.
* **Implementar la importación de censo desde _csv_**: Se puede importar un censo directamente utilizando un archivo _csv_.
* **Implementar autenticación por _email_ en el sistema**: Al autenticarse en el sistema, ya sea como usuario administrador o para realizar votaciones puede utilizarse la pareja de _email/password_ en vez de ya implementada nombre de usuario/password.
* **Implementar mensaje emergente con los resultados al hacer _tally_**: Al hacer un _tally_ de una votación terminada se muestra por pantalla un mensaje con los votos que han recibido las opciones en las que se ha votado.

Para lograr votar como administrador, un usuario deberá hacer login como superusuario en _/admin_ y crear una _auth_ cuya url sea la url en la que esté desplegada la aplicación, una vez hecho esto deberá crear las preguntas, que tendrán diferentes opciones (mínimo 2). Ahora el usuario podrá crear una votación especificando un nombre y descripción únicos, la/s pregunta/s que quiera encuestar y seleccionar el _auth_ creado anteriormente. Una vez se ha creado la votación se deberá iniciar usando la opción _Start_ en el menú desplegable dentro del listado de votaciones, con esta acción se añadirán al censo todos los superusuarios del sistema, por lo que no hará falta añadirlos manualmente, eso sí, para incluir más usuarios en el censo habría que, o bien añadirlos uno a uno manualmente con la _ID_ del usuario y la _ID_ de la votación (podemos obtener ambas desde la url para editarlos), o bien añadir un fichero _csv_ a _/census/upload_ con el siguiente formato:

![image](https://user-images.githubusercontent.com/60976606/148803730-066bec7b-7267-4e16-95de-610755f956ba.png)

Una vez se hayan añadido al censo los usuarios que vayan a votar, tendrán habilitado el voto desde _/booth/x/y_ donde _x_ es la _ID_ de la votación e _y_ es la _ID_ de la primera pregunta de la votación. Cuando se decida terminar la votación, se accederá de nuevo a _/admin/voting/voting_, se seleccionará la votación y se marcará en el menú desplegable la opción _Stop_, una vez parada, podremos seleccionar la opción _tally_ dentro del desplegable para recontar los votos. Tras ejecutarse el recuento, saldrá un mensaje emergente en la parte superior de la página indicando las opciones de la votación que han recibido votos y los votos que ha recibido cada una, además, se recibirá un correo en el _email_ asignado al usuario que inicia el recuento que contendrá el número total de votos que ha recibido la votación.

Además, hemos implementado que al ir a la url _/visualizer/x_ siendo _x_ el _ID_ de la votación, podremos ver qué porcentaje del censo a votado y el número de votos reales a tiempo real

![image](https://user-images.githubusercontent.com/60976606/148810638-d7c70fdf-3783-4447-85fc-3ef3673cdcca.png)


## **3. Visión global del proceso de desarrollo**
En esta sección se explicarán los procesos que se han seguido durante el desarrollo del proyecto.

La herramienta de gestión principal del proyecto será Github. Al tratarse se un proyecto single tendremos un repositorio general como grupo.
Para poder realizar nuestras tareas durante el proceso de desarrollo del proyecto se ha creado nuestro repositorio de grupo a partir del que nos aporta la asignatura como proyecto base "Decide"

Durante el desarrollo, existen distintas fases y metodologías a seguir (como hacer eventos que se repiten a lo largo del desarrollo):

* Reuniones: Principalmente sesiones online a través de discord. Se repartirán las tareas, atenderán los ruegos y peticiones de los miembros y se trataran temas referentes al proyecto.

* Issues: Se crearán en Github y cada una corresponderá a un incremento del sistema. Es muy importante cumplimentar toda la información requerida de cada issue:
   * **Título**: nombre de la tarea. Si es una nueva feature, empezará por "Implementar...", si es una incidencia, comenzará por "Incidencia:"
   * **Personas asignadas**: Un desarrollador y una persona encargada de revisar la pull request que cierre la task cuando esté lista.
   * **Etiquetas**: una definirá el tipo de issue (feature, configuration, documentation, deployment...) y otra etiqueta para la prioridad. Se usará la etiqueta bug en caso de que se corresponda con un bug a fixear (la issue empezará por Fallo....)
   * **Proyecto**: El proyecto será uno único durante toda la linea de tiempo de desarrollo del proyecto.
   * **Milestone**: Relacionará la tarea con un milestone próximo para el cual deberá estar la tarea realizada.

  Las issues pasarán por el sistema habitual de estados, desde su creación en "To Do", pasando por "In progress", hasta llegar a "Done", donde será * * 
  revisada antes de ser cerrada. Si una issue está en "Done" y se detecta algún error, volverá a "In progress".

* Política de ramas: Utilizaremos el sistema que conocemos llamado GitFlow. Con esta metodología, crearemos una rama "develop" a partir de "master". La rama master contendrá las versiones mayores y principales del proyecto, lista para entregables. Para trabajar en incrementos se utilizará una rama "feature" a partir de "develop" y cuando esté finializada se incorporará de nuevo a "develop". Siempre que haya que solucionar algun bug se creará una rama "fix" a partir de "develop". Cuando develop llegue a una versión de preproducción, se sacará una release de develop, y si no se detectan bugs, se mergeará a master como versión de publicación, si se diesen bugs, se solucionan y se mergean a master y develop. Si los fallos salen sobre master, se creearán ramas de hotfix sobre master. **Se explicará con detenimiento en el punto relacionado con la gestión de entregas.**

* Funcionalidades: se utilizará la rama correspondiente a dicha funcionalidad descrita en la issue (EJ: para la issue de feature #18 -> feature/18). Para subir las nuevas funcionalidades, se utilizará la política de commits descrita en esta documentación.

* Pull Request: Cada vez que una tarea esté lista para ser integrada en el proyecto, se hará una pull request con los cambios. Los nuevos cambios irán a la rama develop y será revisada por otro miembro para aceptarse o rechazarse.

* Github Actions: Hemos usado github actions para la integración continua realizando una build automática ejecutando todos los tests para comprobar el coverage y que todo funciona correctamente cada vez que se mergea/pusea a la rama "develop-workflows".

* Codacy: Se utilizará para realizar un análisis del código para buscar la máxima calidad y encontrar posibles problemas de seguridad y bad smells a corregir.

* Heroku: Mediante esta herramienta vamos a ser capaces de desplegar nuestra aplicación de manera remota, ya que al tratarse de un servicio de computación en la nube nos permitirá realizar un alojamiento de la aplicación que estamos desarrollando.

* Clockify: Herramienta de gestión y control del tiempo invertido en tareas. Para contabilizar el tiempo de desarrollo en una issue, se creará una tarea en el proyecto en cuestión con el nombre "Issue #XX desarrollo" y en el caso de contabilizar el tiempo de revisión, será "Issue #XX revisión", siendo XX el código de la issue en cuestión.

* Docker: esta herramienta la vamos a utilizar para el despliegue de la aplicación dentro de un contenedor de software.

Como ejemplo, se sugiere una incidencia generada debido a cambios en otras features de compañeros, y habría que añadir por ejemplo, nuevos atributos en algún modelo:

Creamos la issue atendiendo al apartado que explica la _Gestión de Incidencias_. Esta issue se completará añadiendo una persona encargada y otra revisora, así como sus etiquetas correspondientes. Después, la issue se pasará a “To Do” cuando se empiece a abordar y se resolverá creando la rama “_fix/editModel_” tal y como se explica en el apartado _Gestión del código fuente_. El desarrollador trabajará en local y una vez haya finalizado realizará el _commit_ siguiendo las pautas comentadas a modo de plantilla en el apartado de _Gestión del código_ _fuente_, asociando la _issue_ en el mensaje de _commit_ (Issue #X) junto a una breve explicación.

Una vez hecho el _push_ y observado que los cambios están presentes en la rama, se debe realizar la _pull request_ a _develop_, donde el compañero asignado para revisión deberá realizar esta revisión para poder después aceptar o rechazar los cambios sugeridos en la _pull request_. Si se acepta, se mergeará la rama a develop y si se rechaza, se continuará desarrollando en la rama hasta resolverse las incidencias.

A continuación de aceptarse la pull request, la issue pasará a la columna "Done", y la cerrará el miembro encargado de revisar la tarea.

Tras haberse implementado los cambios en develop, y contener esta una versión de pre-producción, se sacará una rama release, donde si se producen bugs, se solucionarán y se integrará la rama en develop y en master.Tras comprobar que no hubiesen errores y está listo se mergeará a master siendo ya una versión de publicación. Si se detectan errores, se arreglarán creando una hotfix/X.Y.Z donde X Y Z es la versión de master que contenía el bug.

Por último, en master se volverán a realizar pruebas de cobertura y se tendrá configurado el despliegue automático con Heroku (con la rama de develop-workflows, que estára actualizada en código), para que cuando todo termine sin errores se despliegue correctamente.

## **4. Entorno de desarrollo**

Todos los miembros del equipo comparten entorno de desarrollo:

* Ubuntu 20.04 de forma nativa en sus ordenadores, utilizando ambos la versión 3.8.10 de Python y Visual Studio Code para programar.

A continuación, se exponen los pasos que se deben seguir para la instalación del sistema y desplegarlo en nuestra máquina local:

* Para realizar estos pasos, es necesario tener instalado git, postgres, Python, entorno virtual y librerias y tener un archivo local_settings.py.

  * sudo apt-get update
  * sudo apt-get install python3 python3-venv python3-pip postgresql libpq-dev                      

* Para obtener el proyecto en nuestro equipo hacemos git clone https://github.com/decide-single-chullo/decide.git
* Luego, en la misma carpeta en la que tengamos el repositorio, hacemos python3 -m venv nombredelentorno para crear nuestro entorno virtual. Hacemos source nombredelentorno/bin/activate/ para abrir el entorno virtual.
* Dentro del entorno, hacemos cd decide y ejecutamos el comando pip install wheel y después pip install -r requirements.txt para tener las dependencias instaladas.
* Las dependencias dentro de requirements.txt son las siguientes:
  * Django==2.0
  * pycryptodome==3.6.6
  * djangorestframework==3.7.7
  * django-cors-headers==2.1.0
  * requests==2.18.4
  * django-filter==1.1.0
  * psycopg2==2.8.4
  * django-rest-swagger==2.2.0
  * coverage==4.5.2
  * django-nose==1.4.6
  * jsonnet==0.12.1
  * django-heroku
  * gunicorn

Estas dependencias nos permiten tanto desplegar en local como ser capaces de desplegar en Heroku. Además de estas nombradas, se necesitan otras herramientas para pruebas, virtualización,... entre otras cosas. Estas son:
* Locust, Selenium, Chromium y su chromedriver, Docker y sus dependencias, Vagrant y Ansible

* Creamos nuestra base de datos en postgres con los siguientes comandos:
  * sudo su – postgres, para abrir postgres.
  * psql -c "create user decide with password 'decide'", para crear nuestro usuario.
  * psql -c "create database decidedb owner decide", para crear la base de datos asociada a nuestro usuario.
  * exit, para salir de postgres.
* Ahora, haremos cd decide para entrar en la carpeta decide donde se encuentra el archivo manage.py y una vez dentro hacemos:
  * ./manage.py migrate, para realizar las migraciones necesarias a nuestra base de datos.
  * ./manage.py createsuperuser, que iniciará el proceso para crearnos un superusuario en la aplicación y poder acceder a la parte de administración de django. Rellenamos los campos que nos pide.
  * ./manage.py runserver para lanzar la aplicación, a la cual podremos acceder en http://localhost:8000, y ya tendríamos corriendo decide, solo haría falta ejecutar este comando cada vez que queramos arrancar la aplicación.

Por último, para el que solo quisiera desplegar decide en su máquina y no quiera tocar nada del código, puede optar por usar Docker y seguir los siguientes pasos:

* git clone https://github.com/decide-single-chullo/decide.git para obtener el proyecto.
* Luego, cd decide y entramos en la carpeta docker con cd Docker
* Dentro de la carpeta hacemos docker-compose up
* Cuando se ejecute el proyecto, accedemos a la línea de comandos del contenedor con el comando

`docker exec -it decide_web sh`

* Dentro de la línea de comandos del contenedor declaramos las variables de entorno con los comandos, donde XXXX e YYYY son valores que tendrán que proporcionar los alumnos debido a que no podemos poner credenciales en github por obvias razones:

`USER_MAIL='XXXX'`

`USER_MAIL_PASSWORD='YYYY'`

`export USER_MAIL`

`export USER_MAIL_PASSWORD`

* Después de esto, el contenedor estaría totalmente listo con la aplicación corriendo




## **5. Gestión de incidencias**

Tras identificarse una incidencia, se añadirá al proyecto del repositorio de Github para que esté gestionada en el tablero Kanban (columna "To Do" nada más crearse). Tras ser asignada a un miembro, este pasará a completar información sobre la misma y a moverla a la columna "In progress" en el momento en el que empiece a trabajar en ella. Cuando esté terminada y en la columna "Done", el revisor de la incidencia será el responsable de verificar que está resuelta, mergear los cambios y cerrar la issue. Si hubiera algún problema (como detectarse que no está resuelta correctamente), se volvería a mover a "In progress".

El identificador principal de cada issue será el número identificativo que le da Github (#XX), siendo XX este número en cuestión.

La incidencia tendrá una **plantilla** (ejemplo para una feature):
* **Título**: Implementar la creación de votaciones con más de una pregunta.

* **Asignados**: Una persona asignada para solucionar la incidencia y otra para su posterior revisión. 

* **Descripción**: Detallando lo que hay que hacer e información sobre la issue (relevante). 

* **Etiqueta**: indicando el tipo de issue y prioridad de la misma.

Aquí un ejemplo:

![imagen](https://user-images.githubusercontent.com/61095887/148647262-4f76980d-0446-4ef3-9a23-a9a08cffe037.png)

Nuestro equipo ha distinguido los siguientes tipos:

* documentation
* bug
* feature
* configuration
* deployment
* high/medium/low priority

Según que etiqueta contenga la incidencia, se definen los tipos:

* Para las issues de **Documentation**: Son aquellas en las que se requiere la redacción de algún tipo de documento que luego debe ser añadido al proyecto. Su título será el nombre del documento o apartado dentro de la wiki a desarrollar. No requieren creación de rama y pueden ser autoasignables. Todas estas tareas serán revisadas en común, en la revisión final de la wiki del repositorio.

* Para las issues de **Bug**: aquellas relacionadas con la resolución de algún fallo de nuestro sistema. Si alguien observa un problema, debe redactar él mismo una incidencia en la que lo explique. Esta incidencia, en caso de tratarse de un fallo, contará de un título descriptivo que indique brevemente dónde está el fallo y luego en la descripción de la misma se explicará más detalladamente cuál es el problema, los pasos que hay que seguir para replicarlo y una imagen que lo muestre, opcionalmente. Si se tratara de un comportamiento no deseado, simplemente se indicará qué es lo que está mal y el comportamiento que se desea obtener. En ambos casos, la **plantilla** es la siguiente:
La incidencia tendrá una **plantilla** (ejemplo para una feature):
  
  * **Título**: Incidencia: titulo breve descriptivo de la incidencia.

  * **Asignados**: Una persona asignada para solucionar la incidencia (puede ser quien crea la issue u otra, a decidir por quien cree la issue), y asignará otra como revisor (su pareja). 

  * **Descripción**: Descripción del bug en general, comentar como proceder para replicar el problema y por ultimo dar algunas posibles claves de lo que puede estar fallando si se conoce. Añadir al final de la descripción quien es el revisor de los dos miembros asignados en la issue.

  * **Etiqueta**: indicando que es de tipo bug y su prioridad.

Ejemplo de una issue de bug:

![imagen](https://user-images.githubusercontent.com/61095887/148647564-3dda4406-327a-43bf-b86b-fe10ae4d6509.png)


* Para las issues de **Feature**: se produce un incremento en la funcionalidad del sistema. En este caso, el título sería de la forma “Título descriptivo”, y la descripción contendría un breve resumen de lo que hay que hacer y los roles asignados, como se explicaba más arriba.

* Para las issues de **Configuration**: se configuran y modifican elementos que no suponen un incremento de la funcionalidad como tal, pero que nos permite hacer cosas como desplegar la aplicación en Docker. La creación de este tipo de incidencias sería igual a las de la etiqueta Feature.

* Para las issues de **Deployment**: son aquellas relacionadas con el despliegue de la página en la web, en nuestro caso en una app de Heroku. La creación de este tipo de incidencias también sigue el mismo procedimiento que las incidencias con la etiqueta Feature. 


## **6. Gestión del código fuente**

### **6.1 Estructura de la organización**
Trabajaremos en nuestro repositorio de grupo al ser un proyecto de tipo single. Aquí iremos subiendo los cambios y gestionando las incidencias y cambios que surjan.

### **6.2 Política de ramas**

Para el flujo de código y ramas en nuestro repositorio, usamos GitFlow debido a que hemos trabajado antes con esta política de ramas y esto es positivo de cara a mejorar nuestra eficiencia y optimización del trabajo.

Por tanto, podemos distinguir dos ramas principales:

* Master: versión en producción, todo lo que se suba a esta rama tiene que estar preparado y revisado correctamente.
* Develop: rama en la cual se introducen las nuevas funcionalidades y se desarrollarán futuras versiones principales del proyecto.

**Ramas para features:**

* Para trabajar en nuevos incrementos o funcionalidades en el proyecto se crea una rama desde develop. 
* El nombre será "feature/XX" siendo XX el identificador de la issue asociada a la feature.
* Una vez estar listas, estas se integrarán en la rama de desarrollo (develop).

**Ramas para preparar lanzamientos:**

* La rama release nace cuando develop tiene una versión revisada y lista para entrar en pre-producción. Por lo tanto la rama release se crea desde develop,y se nombra con la versión que corresponda, por ejemplo, la primera versión de release será _release/1.0.0_ e irá aumentando en versión aplicando la teoría de gestión de versiones mayores, menores o arreglos. Esta rama _release/1.0.0_ contiene una versión previa a una versión de producción, hasta que se mergee a master y se convierta en una versión final de entrega.
* Si se hacen correcciones en la rama release, se deberá mergear tanto en master como en develop, para mantener ambas ramas actualizadas y corregidas.

**Ramas para bugs durante la fase de implementación:**
* Para esto, deberemos crear una incidencia como se indicó anteriormente. Una vez que un miembro del equipo sea asignado a su resolución, deberá crearse una rama de fix desde develop que se llamará fix/nombre, donde el nombre sea lo más parecido posible a la issue de la incidencia.

**Ramas para bugs durante la fase de producción:**
* Se debe crear una rama hotfix desde la rama master. El nombre sera hotfix/X.Y.Z, donde "X.Y.Z" será la versión de master en ese momento. Es importante destacar que esta rama debe mergearse a master y a develop, puesto que ambas contendrán el bug.

### **6.3 Técnicas de Testeo**

En el proceso de gestión de código de nuestro proyecto, como en la mayoría de los proyectos, la importancia del testeo ha aumentado gradualmente según los miembros han desarrollado más y más sobre el proyecto.

Los miembros de desarrollo han tenido como principal acuerdo desarrollar los tests de las funcionalidades que han tenido que añadir ellos mismos como incrementos, y también, si fuese necesario por cumplir mínimos, añadir algunos más de operaciones, modulos o métodos que faltasen por testear.

Hablando un poco más sobre las técnicas de diseño de pruebas que hemos estudiado en la asignatura, durante el proceso de testing de decide-single-chullo, hemos utilizado las siguientes técnicas:

* 1. Particiones equivalentes (_equivalent partitioning_)
* 2. Valores límite (_boundary analysis_)
* 3. Errores conocidos (_error guessing_)
* 4. Cobertura _CRUD_

Hemos tenido en cuenta el uso de **_Particiones equivalentes_** gracias al cual hemos aplicado "_inputs_" de datos divididos en grupos con un total similar comportamiento durante el _testing_, es decir cada una de las subdivisiones de estos conjuntos funcionan igual que las otras subdivisiones, y favoreciendo a acotar mucho el número de tests a realizar ya que es suficiente con utilizar uno de cada grupo de cada "partición equivalente" para probar su funcionamiento.

Para el caso de los **_Valores límites_**, cuyo nombre es bastante descriptivo y tiene bastante relación con la técnica de **Particiones equivalentes**, ya que va enfocada en poner interés en probar valores límites dentro de un rango de valores a probar, o valores disponibles a tener en cuenta. Esta técnica a la hora de idear y construir _tests_ ayuda a reducir el tiempo de creación de _tests_ y de hacer _tests_ justos pero cubriendo lo necesario.

De la técnicas más usadas en experiencias en otros proyectos, se encuentra **_Error guessing_**, una técnica que se define como utilizar la intuición o, la experiencia previa, en errores conocidos que son muy usuales en tipos de proyectos con los que nos enfrentamos en nuestra carrera. Por ejemplificar esta técnica, podemos destacar la comprobación de divisiones entre 0, hacer _submit_ de valores no permitidos o hacer _upload_ de archivos no permitidos, entre otras.

Por último, en la técnica de la _**Cobertura CRUD**_, teniendo en cuenta que hemos realizado tests sobre incrementos o funcionalidades que hemos añadido en decide, los miembros que han realizado incrementos que suponen cambios en modelos o cambios en como se realizan operaciones CRUD, ha realizado su tests teniendo en cuenta la importacia de probar toda la linea de cobertura de _CREATE_, _READ/RETRIEVE_, _UPDATE_ Y _DELETE_.

En lineas generales son las técnicas que más en cuenta hemos tenido a la hora de idear tests y en los debates en reuniones cuando existian dudas a la hora de como afrontar la creación de tests, para hacerlos más eficientes respecto al tiempo que se invierte en ellos.

### **6.4 Commits**

Se va a definir una política sencilla para proceder en caso de realizar commits:

* Tipo: feature, fix, refactor y docs.
* Asunto: tras el tipo correspondiente, una breve descripción del commit. Ej: feature:Se ha añadido el borrado de X.
* Cuerpo: descripción de lo realizado en el commit. Se menciona la issue asociada al commit.  

A continuación un ejemplo de un commit realizado correctamente:

![imagen](https://user-images.githubusercontent.com/61095887/148647124-4a8ffb13-234e-42a4-b378-0fdc8150b60e.png)


### **6.5 Pull requests**

Cada desarrollador tendrá una pareja a la que revisará los pull requests que haga y se encargará de hacer el merge una vez compruebe que todo está correcto, y viceversa.

Las parejas son:

* Enrique González y Alejandro Baños.
* Manuel Bueno y Juan Luis Muñoz.
* Pablo Santos y José Martin.

El proceso definido para la revisión de una tarea que esté lista para ser revisada será el siguiente.

* El desarrollador pasará la tarea a la columna "Done".
* El desarrollador creará la Pull Request de la rama en cuestión a mergear.
* El revisor desplegará el sistema en su máquina y probará su implementación.
* Si no encuentra ningún problema comentará la PR y la aprobará dando por cerrada la PR y mergeandose. También cerrará la Issue.
* Si el mergeo tiene conflictos, es el revisor quien con ayuda del que abre la PR, resuelve y después, mergea.
* Si encuentra algún problema lo comentará en los comentarios y rechazará el mergeo, devolviendo la tarea a "In progress" (issues).

Ejemplo de una pull request cerrada y mergeada tras su revisión:

![imagen](https://user-images.githubusercontent.com/61095887/148647436-b4d05f51-ec6d-425d-9289-b9a49a5b71ff.png)

## **7. Proceso y gestión: integración continua**
Para la integración continua en nuestro proyecto hemos optado por usar Github actions para ejecutar un conjunto de instrucciones cada vez que se hace push a esta rama o un merge. Estas instrucciones contienen comandos para la ejecución de migraciones, variables del entorno necesarias para la ejecución del proyecto y ejecuta todos los tests del proyecto, además de mostrar el coverage de la aplicación. El fichero tiene este formato:

![image](https://user-images.githubusercontent.com/60976606/148824918-25d06cdc-30c4-48ba-82c6-3c5133ea08a2.png)

Como podemos observar, se especifica la base de datos y se instalan todos los requirements, además de codacy, que no está incluido en el requirements.txt. En los steps para ejecutar los tests se especifican las siguientes líneas de código:

`USER_MAIL='${{ secrets.USER_MAIL }}'`

`USER_MAIL_PASSWORD='${{ secrets.USER_MAIL_PASSWORD }}'`

`export USER_MAIL`

`export USER_MAIL_PASSWORD`

Estas líneas son dependencias de las librerías que usamos para el envío por correo del recuento de votos y son necesarias para ejecutar cualquier comando de "./manage.py", cogen de los _secrets_ del repositorio las credenciales desde las que se envía el correo. Es importante recalcar que hemos intentado realizar un despliegue automático al completar el _build_ y, de hecho, lo conseguimos para el M2, aún así, al incorporar las nuevas funcionalidades no hemos sido capaces de automatizar el despliegue de esta manera, por lo que al final optamos por volver a usar la rama _develop-heroku_ para hacer un despliegue independiente. Los test de _selenium_ no hemos conseguido que funcionaran con _actions_ ya que daban error de _timeout_ aún especificando que se instalen las dependencias de _selenium_ en el script, por lo que en la rama están actualmente comentados.

## **8. Proceso y gestión: lanzamiento, despliegue y entrega**

### **8.1 Lanzamiento**

Como se ha explicado con anterioridad, al hacer uso de GitFlow, con develop lista para entrar en análisis de pre lanzamiento, se saca una rama release de develop. Esta rama tendrá el nombre de release/1.0.0, y estos cambiarán de la forma que si se genera una nueva versión de lanzamiento aumente la X (2.0.0), o si se corrigen bugs menores (2.0.1) o errores importantes (2.1.0). Tras tener la rama release/X.Y.Z, correctamente revisada y preparada, se hace una pull request de la rama de release a master, donde se encuentra el código en producción, y se acepta, mergeando la rama de release a master. 

### **8.2 Despliegue**

Ese proceso pasa por la gestión de integración continua, a través de la rama develop-workflow, se gestiona la construcción y el despliegue tal como se vio en las prácticas de la asignatura.

Los pasos definidos según la configuración son:

 * Ejecutar los tests
 * Cobertura de codacy
 * Despliegue en Heroku
 
Si todo funciona correctamente, tras el commit que ejecute todo este proceso, se desplegará automaticamente en Heroku.

### **8.3 Entregas**

La unión de release con master siempre llevará un versionado para controlar las versiones en producción y sus correcciones.

Para el entregable de documentación se realizará una revisión grupal de todos los puntos, viendo que se cumplen los mínimos y está en general lo mejor posible.

Para identificar los entregables utilizaremos la típica nomenclatura de X.Y.Z, donde en la X observaremos "major changes", en la Y observaremos los "minor changes", y la Z se usará para parches menores que no sean considerados ni increments.

Esta nomenclatura se usarán en las ramas releases y en el versionado de github asociado a la rama master.

## **Ejercicio de propuesta de cambio**

En este apartado se detallarán los pasos necesarios para llevar a cabo de manera correcta un cambio en el proyecto. Para ello, analizaremos una [tarea real ](https://github.com/decide-single-chullo/decide/issues/12) ya existente en el proyecto: poder crear un censo a partir de un csv.

![image](https://user-images.githubusercontent.com/72545577/148647792-a014480a-2c05-4dc9-8ee3-2c01bf57aa94.png)

En primer lugar, uno de los miembros del equipo accede al panel de Issues del repositorio y pulsa el botón de crear issue:

![image](https://user-images.githubusercontent.com/72545577/148647826-944bff73-456e-4ccc-a49c-c0ee7cf69b75.png)

Aquí se crea la tarea según la plantilla que se encuentra en el apartado **Gestión de incidencias**, se añaden las etiquetas y los asignados pertinentes: 

![image](https://user-images.githubusercontent.com/72545577/148647877-47e2cf98-6d92-4a08-9e4e-ea7e9afb5f31.png)

A continuación, uno de los asignados de la tarea, encargado de desarrollarla, clona el repositorio en local: 

`git clone https://github.com/decide-single-chullo`

Y creamos una rama con el formato descrito en el apartado **Visión global del proceso de desarrollo**, a partir de develop con los comandos:

`git checkout devevelop`

`git checkout -b "feature/12"`

A continuación se usará VScode para editar el código del proyecto lo necesario para llevar a cabo el incremento. Se realizarán pruebas informales y crearán tests pertinentes para cerciorarnos de que el cambio en la aplicación se efectúa de manera correcta y sin afectar a los demás módulos. Para ejecutar los tests del proyecto se usa el comando:

`./manage.py test`

Después de haber pasado los tests y comprobado que tanto el cambio como la aplicación en general funcionan correctamente, pasamos a subir el cambio al repositorio con los comandos. Para ello, primero miramos los distintos cambios que hemos realizado en los documentos y seleccionamos aquellos archivos que realmente queremos subir, pera no subir archivos de configuración o migraciones de django:

`git status` para ver los cambios que hemos realizado

`git add nombre_del_archivo` para poner un archivo en stage.

`git commit -m "feature: Implementacion de importación de censo desde csv" -m "Se ha implementado la funcionalidad para importar censos desde un archivo csv. El formato del archivo debe ser: primera columna, id de la votacion, segunda columna, id del votante. Cada fila es un nuevo censo. Se permite la duplicacion de censos mediante la importacion, se abordara el problema mas adelante. Issue#12."` para subir los cambios al repositorio local

`git push` para subir los cambios al repositorio remoto

A continuación, la persona que ha desarrollado la tarea, cierra la issue correspondiente y abre la pestaña de pull request del repositorio en github y  crea una pull request desde la rama en la que ha estado trabajando hasta develop, explicando a su vez todos los cambios que lleva dicha pull request:

![image](https://user-images.githubusercontent.com/72545577/148647950-97dfe046-b485-4920-a528-74c5d57883cf.png)

Luego, el otro asignado de la tarea en el tablero es el encargado de revisar la tarea y que tanto el incremento como la aplicación en general funcionan correctamente. Después de haberlo comprobado, pone un comentario en la pull request, la confirma y se lleva a cabo el merge a develop. Por último, el encargado de la revisión de la tarea se encarga también de cerrar la tarea

## **Conclusiones y trabajo futuro**
Nos gustaría destacar el uso de git, que aunque al principio nos costase y no estuviéramos acostumbrados a utilizarlo desde la consola. A medida que hemos avanzado en el proyecto ha sido muy útil el uso, para por ejemplo cambiar de rama, clonar el repositorios, arreglar commits y recuperar versiones de commits anteriores.

Respecto, al trabajo dentro del grupo hemos seguido el "pair programming", que consistía en que un miembro de la pareja realizaba el incremento/incidencia y el otro miembro del grupo la revisaba, ya que es un modo que hemos utilizado en otras asignaturas y que nos ha resultado muy útil y fácil de aplicar.

Creemos que el hecho de haber trabajo con un framework, como es Django, poco visto en la carrera, hubiera sido beneficioso para agilizar nuestra trabajo, 
el haber tenido una clase en la que se nos explicase un poco su funcionamiento. Esto habría hecho que le hubiéramos tenido que dedicar algo menos a investigar y habernos dedicado mas tiempo a la gestión de la configuración y a la integración continua que creemos lo mas importante de 

Por ultimo, nos gustaría destacar, la utilidad de esta asignatura. Ya que es algo diferente con respecto a las otras asignaturas que cursamos durante la carrera y permite iniciarnos en otra rama de la informática, como es 'DevOps', es decir la gestión de la configuración.

Como posibles propuestas de mejora dentro de Decide:
- Unificar el botón de Stop y Tally, ya que mayoritariamente cuando se para la votación se quiere hacer el recuento de esta.
- Utilizar URLs mas acertadas para las APIS