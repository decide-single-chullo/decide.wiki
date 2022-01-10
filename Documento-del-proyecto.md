* **NOTA:** Ante cualquier similitud de información que haya entre el README.txt del apartado _Code_ de _github_ y esta _Wiki_, se priorizará y tendrá preferencia siempre, el contenido que se presenta en el apartado a continuación, es decir, esta documentación.

## **1. Resumen ejecutivo**
Nuestro objetivo como proyecto _Single_ era mejorar e implementar nuevas funcionalidades al sistema de voto electrónico _Decide_, que es un proyecto de origen educativo, utilizando el _framework_ de desarrollo web _Django_ basado en _Python_; siguiendo prácticas de integración continua, de gestión de incidencias y de gestión de código fuente.

Nuestro grupo, al ser de proyecto tipo _Single_, se ha centrado en seguir las directrices de la guía de la _Wiki_ de la asignatura para saber cómo afrontar los incrementos y la gestión general. Las funcionalidades que hemos añadido en nuestros incrementos se verán con más detalle en la descripción del sistema.

Las herramientas que hemos utilizado son: para la integración continua _GitHub Actions_, para calidad del código _Codacy_, para el despliegue _Heroku_, para el repositorio de código y la organización de tareas _GitHub_, y para la medición de los tiempos dedicados a cada tarea _Clockify_.
En general son las herramientas proporcionadas por la asignatura, el uso de estas y sus distintas gestiones se tratan más a fondo en el resto de la _Wiki_. 

### **1.1 Indicadores del proyecto**

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| --- | --- | --- | --- | --- | --- | --- |
| Baños González, Alejandro ***<sub>1</sub>** | 59 | 22 | 834 | 6 | 18 | _API_ censo y mensaje emergente tras recuento de votos |
| Bueno Gómez, Manuel | 62 | 31 ***<sub>2</sub>** | 462 | 8 | 26 | Votación con varias preguntas |
| González Boza, Enrique| 44 | 19 | 218 | 9 | 17 | Nombre votación único, descripción pregunta único y autenticación por _email_ |
| Martín Sánchez, José | 43 | 11 | 150 | 6 | 7 | Mostrar estadísticas de la votación |
| Muñoz Navarro, Juan Luis | 42 | 18 | 213 | 6 | 16 | Enviar _email_ con el recuento |
| Santos Ortiz, Pablo | 45 | 23 | 925 | 6 | 15 | Importación del censo en formato _.csv_ |

***

**ACLARACIONES:**
* ***<sub>1</sub>** Alejandro Baños González ha realizado _commits_ desde dos distintos perfiles (alejandro y alebangon), ya que ha usado tanto la consola como una interfaz de _git_. Se le han sumado los _commits_ a [alebangon](https://github.com/alebangon) (ver git log --oneline)
* ***<sub>2</sub>** Manuel Bueno Gómez tiene varios _commits_ de más respecto a los compañeros debido a _mergeos_ de _develop_ a las ramas necesarias, arreglos de incidencias previos a la entrega del M3 (_Heroku_) y de sus tareas del M2 (_bugfixes_)

Para las horas del proyecto por miembro y tarea, ver informe de _Clockify_ aquí: ([Informe](https://github.com/decide-single-chullo/decide/files/7842259/Clockify_Time_Report_Summary_10_28_2021-01_10_2022.pdf))


La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* **Commits**: todos los _commits_ hechos por miembros del equipo, sin contar los _commits_ previos a nuestro _fork_.
* **LoC** (líneas de código): todas las líneas insertadas por cada miembro del equipo individualmente y no las que ya existían.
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

La herramienta de gestión principal del proyecto será _Github_. Al tratarse se un proyecto _Single_ tendremos un repositorio general como grupo.
Para poder realizar nuestras tareas durante el proceso de desarrollo del proyecto se ha creado nuestro repositorio de grupo a partir del que nos aporta la asignatura como proyecto base Decide.

Durante el desarrollo, existen distintas fases y metodologías a seguir (como hacer eventos que se repiten a lo largo del desarrollo):

* Reuniones: Principalmente sesiones _online_ a través de _Discord_. Se repartirán las tareas, atenderán los ruegos y peticiones de los miembros y se trataran temas referentes al proyecto.

* _Issues_: Se crearán en _Github_ y cada una corresponderá a un incremento del sistema. Es muy importante cumplimentar toda la información requerida de cada _issue_:
   * **Título**: nombre de la tarea. Si es una nueva _feature_, empezará por "Implementar...", si es una incidencia, comenzará por "Incidencia:"
   * **Personas asignadas**: Un desarrollador y una persona encargada de revisar la _pull request_ que cierre la _task_ cuando esté lista.
   * **Etiquetas**: una definirá el tipo de _issue_ (_feature_, _configuration_, _documentation_, _deployment_...) y otra etiqueta para la prioridad. Se usará la etiqueta _bug_ en caso de que se corresponda con un _bug_ a _fixear_ (la _issue_ empezará por Fallo....)
   * **Proyecto**: El proyecto será uno único durante toda la linea de tiempo de desarrollo del proyecto.
   * **Milestone**: Relacionará la tarea con un _milestone_ próximo para el cual deberá estar la tarea realizada.

  Las _issues_ pasarán por el sistema habitual de estados, desde su creación en _To Do_, pasando por _In progress_, hasta llegar a _Done_, donde será * * 
  revisada antes de ser cerrada. Si una _issue_ está en _Done_ y se detecta algún error, volverá a _In progress_.

* Política de ramas: Utilizaremos el sistema que conocemos llamado _GitFlow_. Con esta metodología, crearemos una rama _develop_ a partir de _master_. La rama _master_ contendrá las versiones mayores y principales del proyecto, lista para entregables. Para trabajar en incrementos se utilizará una rama _feature_ a partir de _develop_ y cuando esté finalizada se incorporará de nuevo a _develop_. Siempre que haya que solucionar algun _bug_ se creará una rama _fix_ a partir de _develop_. Cuando _develop_ llegue a una versión de preproducción, se sacará una _release_ de _develop_, y si no se detectan _bugs_, se mergeará a _master_ como versión de publicación, si se diesen _bugs_, se solucionan y se mergean tanto a _master_ como a _develop_. Si los fallos salen sobre _master_, se crearán ramas de _hotfix_ sobre _master_. **Se explicará con detenimiento en el punto relacionado con la gestión de entregas.**

* Funcionalidades: se utilizará la rama correspondiente a dicha funcionalidad descrita en la _issue_ (EJ: para la _issue_ de _feature_ #18 -> _feature/18_). Para subir las nuevas funcionalidades, se utilizará la política de _commits_ descrita en esta documentación.

* _Pull Request_: Cada vez que una tarea esté lista para ser integrada en el proyecto, se hará una _pull request_ con los cambios. Los nuevos cambios irán a la rama _develop_ y será revisada por otro miembro para aceptarse o rechazarse.

* _Github Actions_: Hemos usado github actions para la integración continua realizando una build automática ejecutando todos los tests para comprobar el coverage y que todo funciona correctamente cada vez que se hace _merge/push_ a la rama _develop-workflows_.

* _Codacy_: Se utilizará para realizar un análisis del código para buscar la máxima calidad y encontrar posibles problemas de seguridad y _bad smells_ a corregir.

* _Heroku_: Mediante esta herramienta vamos a ser capaces de desplegar nuestra aplicación de manera remota, ya que al tratarse de un servicio de computación en la nube nos permitirá realizar un alojamiento de la aplicación que estamos desarrollando.

* _Clockify_: Herramienta de gestión y control del tiempo invertido en tareas. Para contabilizar el tiempo de desarrollo en una _issue_, se creará una tarea en el proyecto en cuestión con el nombre _Issue #XX desarrollo_ y en el caso de contabilizar el tiempo de revisión, será _Issue #XX revisión_, siendo _XX_ el código de la _issue_ en cuestión.

* _Docker_: esta herramienta la vamos a utilizar para el despliegue de la aplicación dentro de un contenedor de _software_.

Como ejemplo, se sugiere una incidencia generada debido a cambios en otras _features_ de compañeros, y habría que añadir, para este ejemplo en concreto nuevos atributos en algún modelo:

Creamos la _issue_ atendiendo al apartado que explica la _Gestión de Incidencias_. Esta _issue_ se completará añadiendo una persona encargada y otra revisora, así como sus etiquetas correspondientes. Después, la _issue_ se pasará a _To Do_ cuando se empiece a abordar y se resolverá creando la rama _fix/editModel_ tal y como se explica en el apartado _Gestión del código fuente_. El desarrollador trabajará en local y una vez haya finalizado realizará el _commit_ siguiendo las pautas comentadas a modo de plantilla en el apartado de _Gestión del código_ _fuente_, asociando la _issue_ en el mensaje de _commit_ (_Issue #X_) junto a una breve explicación.

Una vez hecho el _push_ y observado que los cambios están presentes en la rama, se debe realizar la _pull request_ a _develop_, donde el compañero asignado para revisar deberá realizar esta revisión para poder después aceptar o rechazar los cambios sugeridos en la _pull request_. Si se acepta, se _mergeará_ la rama a _develop_ y si se rechaza, se continuará desarrollando en la rama hasta resolverse las incidencias.

A continuación de aceptarse la _pull request_, la _issue_ pasará a la columna _Done_, y la cerrará el miembro encargado de revisar la tarea.

Tras haberse implementado los cambios en _develop_, y contener esta una versión de pre-producción, se sacará una rama _release_, donde si se producen _bugs_, se solucionarán y se integrará la rama en _develop_ y en _master_. Tras comprobar que no hubiesen errores y está listo se _mergeará_ a _master_ siendo ya una versión de publicación. Si se detectan errores, se arreglarán creando una _hotfix/X.Y.Z_ donde _X Y Z_ es la versión de _master_ que contenía el _bug_.


## **4. Entorno de desarrollo**

Todos los miembros del equipo comparten entorno de desarrollo:

* _Ubuntu 20.04_ de forma nativa en sus ordenadores, utilizando ambos la versión 3.8.10 de _Python_ y _Visual Studio Code_ como _IDE_ de programación.

A continuación, se exponen los pasos que se deben seguir para la instalación del sistema y desplegarlo en nuestra máquina local:

* Para realizar estos pasos, es necesario tener instalado _git_, _postgres_, _Python_, entorno virtual y librerías, y además, tener un archivo _local_settings.py_.

  * sudo apt-get update
  * sudo apt-get install python3 python3-venv python3-pip postgresql libpq-dev                      

* Para obtener el proyecto en nuestro equipo hacemos _git clone_ https://github.com/decide-single-chullo/decide.git
* Luego, en la misma carpeta en la que tengamos el repositorio, hacemos _python3 -m venv nombredelentorno_ para crear nuestro entorno virtual. Hacemos _source nombredelentorno/bin/activate/_ para abrir el entorno virtual.
* Dentro del entorno, hacemos _cd decide_ y ejecutamos el comando _pip install wheel_ y después _pip install -r requirements.txt_ para tener las dependencias instaladas.
* Las dependencias dentro de _requirements.txt_ son las siguientes:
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

Estas dependencias nos permiten tanto desplegar en local como ser capaces de desplegar en _Heroku_. Además de estas nombradas, se necesitan otras herramientas para pruebas, virtualización, entre otras cosas. Estas son:
* _Locust_, _Selenium_, _Chromium_ y su _chromedriver_, _Docker_ y sus dependencias, _Vagrant_ y _Ansible_.

* Creamos nuestra base de datos en _postgres_ con los siguientes comandos:
  * sudo su – postgres, para abrir _postgres_.
  * psql -c "create user decide with password 'decide'", para crear nuestro usuario.
  * psql -c "create database decidedb owner decide", para crear la base de datos asociada a nuestro usuario.
  * exit, para salir de _postgres_.
* A continuación debemos declarar algunas variables necesarias para que la aplicación funcione correctamente, con los comandos:
  * USER_MAIL='XXXX'
  * USER_MAIL_PASSWORD='YYYY'
  * export USER_MAIL
  * export USER_MAIL_PASSWORD
* _XXXX_ e _YYYY_ son valores que tendrán que proporcionar los alumnos debido a que no podemos poner credenciales en _github_ por obvias razones
* Ahora, haremos _cd decide_ para entrar en la carpeta _decide_ donde se encuentra el archivo _manage.py_ y una vez dentro hacemos:
  * ./manage.py migrate, para realizar las migraciones necesarias a nuestra base de datos.
  * ./manage.py createsuperuser, que iniciará el proceso para crearnos un superusuario en la aplicación y poder acceder a la parte de administración de _django_. Rellenamos los campos que nos pide.
  * ./manage.py runserver para lanzar la aplicación, a la cual podremos acceder en _http://localhost:8000_, y ya tendríamos corriendo _decide_, solo haría falta ejecutar este comando cada vez que queramos arrancar la aplicación.

Por último, para el que solo quisiera desplegar _decide_ en su máquina y no quiera tocar nada del código, puede optar por usar _Docker_ y seguir los siguientes pasos:

* git clone https://github.com/decide-single-chullo/decide.git para obtener el proyecto.
* Luego, _cd decide_ y entramos en la carpeta _docker_ con _cd Docker_
* Dentro de la carpeta hacemos _docker-compose up_
* Cuando esté levantado el contenedor, abrimos una nueva terminal y accedemos a la línea de comandos del contenedor con el comando:

`docker exec -it decide_web sh`

* Dentro de la línea de comandos del contenedor declaramos las variables de entorno con los comandos, donde _XXXX_ e _YYYY_ son valores que tendrán que proporcionar los alumnos debido ya que no podemos poner credenciales en _github_ por obvias razones:

`USER_MAIL='XXXX'`

`USER_MAIL_PASSWORD='YYYY'`

`export USER_MAIL`

`export USER_MAIL_PASSWORD`

* Después de esto, el contenedor estaría totalmente listo con la aplicación corriendo




## **5. Gestión de incidencias**

Tras identificarse una incidencia, se añadirá al proyecto del repositorio de _Github_ para que esté gestionada en el tablero _Kanban_ (columna _To Do_ nada más crearse). Tras ser asignada a un miembro, este pasará a completar información sobre la misma y a moverla a la columna _In progress_ en el momento en el que empiece a trabajar en ella. Cuando esté terminada y en la columna _Done_, el revisor de la incidencia será el responsable de verificar que está resuelta, _mergear_ los cambios y cerrar la _issue_. Si hubiera algún problema (como detectarse que no está resuelta correctamente), se volvería a mover a _In progress_.

El identificador principal de cada _issue_ será el número identificativo que le da _Github_ _(#XX)_, siendo _XX_ este número en cuestión.

La incidencia tendrá una **plantilla** (ejemplo para una _feature_):
* **Título**: Implementar la creación de votaciones con más de una pregunta.

* **Asignados**: Una persona asignada para solucionar la incidencia y otra para su posterior revisión. 

* **Descripción**: Detallando lo que hay que hacer e información sobre la _issue_ (relevante). 

* **Etiqueta**: indicando el tipo de _issue_ y prioridad de la misma.

Aquí un ejemplo:

![imagen](https://user-images.githubusercontent.com/61095887/148647262-4f76980d-0446-4ef3-9a23-a9a08cffe037.png)

Nuestro equipo ha distinguido los siguientes tipos:

* _documentation_
* _bug_
* _feature_
* _configuration_
* _deployment_
* _high/medium/low priority_

Según que etiqueta contenga la incidencia, se definen los tipos:

* Para las issues de **_Documentation_**: Son aquellas en las que se requiere la redacción de algún tipo de documento que luego debe ser añadido al proyecto. Su título será el nombre del documento o apartado dentro de la _Wiki_ a desarrollar. No requieren creación de rama y pueden ser autoasignables. Todas estas tareas serán revisadas en común, en la revisión final de la _Wiki_ del repositorio.

* Para las _issues_ de **_Bug_**: aquellas relacionadas con la resolución de algún fallo de nuestro sistema. Si alguien observa un problema, debe redactar él mismo una incidencia en la que lo explique. Esta incidencia, en caso de tratarse de un fallo, contará de un título descriptivo que indique brevemente dónde está el fallo y luego en la descripción de la misma se explicará más detalladamente cuál es el problema, los pasos que hay que seguir para replicarlo y una imagen que lo muestre, opcionalmente. Si se tratara de un comportamiento no deseado, simplemente se indicará qué es lo que está mal y el comportamiento que se desea obtener. En ambos casos, la **plantilla** es la siguiente:
La incidencia tendrá una **plantilla** (ejemplo para una _feature_):
  
  * **Título**: Incidencia: titulo breve descriptivo de la incidencia.

  * **Asignados**: Una persona asignada para solucionar la incidencia (puede ser quien crea la _issue_ u otra, a decidir por quien cree la _issue_), y asignará otra como revisor (su pareja). 

  * **Descripción**: Descripción del _bug_ en general, comentar como proceder para replicar el problema y por ultimo dar algunas posibles claves de lo que puede estar fallando si se conoce. Añadir al final de la descripción quien es el revisor de los dos miembros asignados en la _issue_.

  * **Etiqueta**: indicando que es de tipo _bug_ y su prioridad.

Ejemplo de una _issue_ de _bug_:

![imagen](https://user-images.githubusercontent.com/61095887/148647564-3dda4406-327a-43bf-b86b-fe10ae4d6509.png)


* Para las _issues_ de **_Feature_**: se produce un incremento en la funcionalidad del sistema. En este caso, el título sería de la forma “Título descriptivo”, y la descripción contendría un breve resumen de lo que hay que hacer y los roles asignados, como se explicaba más arriba.

* Para las _issues_ de **_Configuration_**: se configuran y modifican elementos que no suponen un incremento de la funcionalidad como tal, pero que nos permite hacer cosas como desplegar la aplicación en _Docker_. La creación de este tipo de incidencias sería igual a las de la etiqueta _Feature_.

* Para las _issues_ de **_Deployment_**: son aquellas relacionadas con el despliegue de la página en la web, en nuestro caso en una _app_ de _Heroku_. La creación de este tipo de incidencias también sigue el mismo procedimiento que las incidencias con la etiqueta _Feature_. 


## **6. Gestión del código fuente**

### **6.1 Estructura de la organización**
Trabajaremos en nuestro repositorio de grupo al ser un proyecto de tipo _Single_. Aquí iremos subiendo los cambios y gestionando las incidencias y cambios que surjan.

### **6.2 Política de ramas**

Para el flujo de código y ramas en nuestro repositorio, usamos _GitFlow_ debido a que hemos trabajado antes con esta política de ramas y esto es positivo de cara a mejorar nuestra eficiencia y optimización del trabajo.

Por tanto, podemos distinguir dos ramas principales:

* _Master_: versión en producción, todo lo que se suba a esta rama tiene que estar preparado y revisado correctamente.
* _Develop_: rama en la cual se introducen las nuevas funcionalidades y se desarrollarán futuras versiones principales del proyecto.

**Ramas para _features_:**

* Para trabajar en nuevos incrementos o funcionalidades en el proyecto se crea una rama desde _develop_. 
* El nombre será _feature/XX_ siendo _XX_ el identificador de la _issue_ asociada a la _feature_.
* Una vez estar listas, estas se integrarán en la rama de desarrollo (_develop_).

**Ramas para preparar lanzamientos:**

* La rama _release_ nace cuando _develop_ tiene una versión revisada y lista para entrar en pre-producción. Por lo tanto la rama _release_ se crea desde _develop_,y se nombra con la versión que corresponda, por ejemplo, la primera versión de _release_ será _release/1.0.0_ e irá aumentando en versión aplicando la teoría de gestión de versiones mayores, menores o arreglos. Esta rama _release/1.0.0_ contiene una versión previa a una versión de producción, hasta que se _mergee_ a _master_ y se convierta en una versión final de entrega.
* Si se hacen correcciones en la rama _release_, se deberá _mergear_ tanto en _master_ como en _develop_, para mantener ambas ramas actualizadas y corregidas.

**Ramas para _bugs_ durante la fase de implementación:**
* Para esto, deberemos crear una incidencia como se indicó anteriormente. Una vez que un miembro del equipo sea asignado a su resolución, deberá crearse una rama de _fix_ desde _develop_ que se llamará _fix/nombre_, donde el nombre sea lo más parecido posible a la _issue_ de la incidencia.

**Ramas para _bugs_ durante la fase de producción:**
* Se debe crear una rama _hotfix_ desde la rama _master_. El nombre sera _hotfix/X.Y.Z_, donde _X.Y.Z_ será la versión de _master_ en ese momento. Es importante destacar que esta rama debe _mergearse_ a _master_ y a _develop_, puesto que ambas contendrán el _bug_.

### **6.3 Técnicas de _Testeo_**

En el proceso de gestión de código de nuestro proyecto, como en la mayoría de los proyectos, la importancia del _testeo_ ha aumentado gradualmente según los miembros han desarrollado más y más sobre el proyecto.

Los miembros de desarrollo han tenido como principal acuerdo desarrollar los _tests_ de las funcionalidades que han tenido que añadir ellos mismos como incrementos, y también, si fuese necesario por cumplir mínimos, añadir algunos más de operaciones, módulos o métodos que faltasen por _testear_.

Hablando un poco más sobre las técnicas de diseño de pruebas que hemos estudiado en la asignatura, durante el proceso de _testing_ de _decide-single-chullo_, hemos utilizado las siguientes técnicas:

* 1. Particiones equivalentes (_equivalent partitioning_)
* 2. Valores límite (_boundary analysis_)
* 3. Errores conocidos (_error guessing_)
* 4. Cobertura _CRUD_

Hemos tenido en cuenta el uso de **_Particiones equivalentes_** gracias al cual hemos aplicado _inputs_ de datos divididos en grupos con un total similar comportamiento durante el _testing_, es decir cada una de las subdivisiones de estos conjuntos funcionan igual que las otras subdivisiones, y favoreciendo a acotar mucho el número de tests a realizar ya que es suficiente con utilizar uno de cada grupo de cada _partición equivalente_ para probar su funcionamiento.

Para el caso de los **_Valores límites_**, cuyo nombre es bastante descriptivo y tiene bastante relación con la técnica de **_Particiones equivalentes_**, ya que va enfocada en poner interés en probar valores límites dentro de un rango de valores a probar, o valores disponibles a tener en cuenta. Esta técnica a la hora de idear y construir _tests_ ayuda a reducir el tiempo de creación de _tests_ y de hacer _tests_ justos pero cubriendo lo necesario.

De la técnicas más usadas en experiencias en otros proyectos, se encuentra **_Error guessing_**, una técnica que se define como utilizar la intuición o, la experiencia previa, en errores conocidos que son muy usuales en tipos de proyectos con los que nos enfrentamos en nuestra carrera. Por ejemplificar esta técnica, podemos destacar la comprobación de divisiones entre 0, hacer _submit_ de valores no permitidos o hacer _upload_ de archivos no permitidos, entre otras.

Por último, en la técnica de la _**Cobertura CRUD**_, teniendo en cuenta que hemos realizado _tests_ sobre incrementos o funcionalidades que hemos añadido en _decide_, los miembros que han realizado incrementos que suponen cambios en modelos o cambios en como se realizan operaciones _CRUD_, ha realizado su _tests_ teniendo en cuenta la importancia de probar toda la línea de cobertura de _CREATE_, _READ/RETRIEVE_, _UPDATE_ Y _DELETE_.

En líneas generales son las técnicas que más en cuenta hemos tenido a la hora de idear tests y en los debates en reuniones cuando existían dudas a la hora de como afrontar la creación de _tests_, para hacerlos más eficientes respecto al tiempo que se invierte en ellos.

### **6.4 _Commits_**

Se va a definir una política sencilla para proceder en caso de realizar _commits_:

* Tipo: _feature_, _fix_, _refactor_ y _docs_.
* Asunto: tras el tipo correspondiente, una breve descripción del _commit_. Ej: feature:Se ha añadido el borrado de X.
* Cuerpo: descripción de lo realizado en el _commit_. Se menciona la _issue_ asociada al _commit_.  

A continuación un ejemplo de un _commit_ realizado correctamente:

![imagen](https://user-images.githubusercontent.com/61095887/148647124-4a8ffb13-234e-42a4-b378-0fdc8150b60e.png)


### **6.5 _Pull requests_**

Cada desarrollador tendrá una pareja a la que revisará los _pull requests_ que haga y se encargará de hacer el _merge_ una vez compruebe que todo está correcto, y viceversa.

Las parejas son:

* Enrique González y Alejandro Baños.
* Manuel Bueno y Juan Luis Muñoz.
* Pablo Santos y José Martin.

El proceso definido para la revisión de una tarea que esté lista para ser revisada será el siguiente.

* El desarrollador pasará la tarea a la columna _Done_.
* El desarrollador creará la _Pull Request_ de la rama en cuestión a _mergear_.
* El revisor desplegará el sistema en su máquina y probará su implementación.
* Si no encuentra ningún problema comentará la _PR_ y la aprobará dando por cerrada la _PR_ y _mergeandose_. También cerrará la _Issue_.
* Si el _mergeo_ tiene conflictos, es el revisor quien con ayuda del que abre la _PR_, resuelve y después, _mergea_.
* Si encuentra algún problema lo comentará en los comentarios y rechazará el _mergeo_, devolviendo la tarea a _In progress_ (_issues_).

Ejemplo de una _pull request_ cerrada y _mergeada_ tras su revisión:

![imagen](https://user-images.githubusercontent.com/61095887/148647436-b4d05f51-ec6d-425d-9289-b9a49a5b71ff.png)

## **7. Proceso y gestión: integración continua**
Para la integración continua en nuestro proyecto hemos optado por usar _Github actions_ para ejecutar un conjunto de instrucciones cada vez que se hace _push_ a esta rama o un _merge_. Estas instrucciones contienen comandos para la ejecución de migraciones, variables del entorno necesarias para la ejecución del proyecto y ejecuta todos los _tests_ del proyecto, además de mostrar el _coverage_ de la aplicación. El fichero tiene este formato:

![image](https://user-images.githubusercontent.com/60976606/148824918-25d06cdc-30c4-48ba-82c6-3c5133ea08a2.png)

Como podemos observar, se especifica la base de datos y se instalan todos los _requirements_, además de _Codacy_, que no está incluido en el _requirements.txt_. En los _steps_ para ejecutar los _tests_ se especifican las siguientes líneas de código:

`USER_MAIL='${{ secrets.USER_MAIL }}'`

`USER_MAIL_PASSWORD='${{ secrets.USER_MAIL_PASSWORD }}'`

`export USER_MAIL`

`export USER_MAIL_PASSWORD`

Estas líneas son dependencias de las librerías que usamos para el envío por correo del recuento de votos y son necesarias para ejecutar cualquier comando de _./manage.py_, cogen de los _secrets_ del repositorio las credenciales desde las que se envía el correo. Es importante recalcar que hemos intentado realizar un despliegue automático al completar el _build_ y, de hecho, lo conseguimos para el M2, aún así, al incorporar las nuevas funcionalidades no hemos sido capaces de automatizar el despliegue de esta manera, por lo que al final optamos por volver a usar la rama _develop-heroku_ para hacer un despliegue independiente. Los _test_ de _Selenium_ no hemos conseguido que funcionaran con _Github actions_ ya que daban error de _timeout_ aún especificando que se instalen las dependencias de _selenium_ en el _script_, por lo que en la rama están actualmente comentados.

## **8. Proceso y gestión: lanzamiento, despliegue y entrega**

### **8.1 Lanzamiento**

Como se ha explicado con anterioridad, al hacer uso de _GitFlow_, con _develop_ lista para entrar en análisis de pre lanzamiento, se saca una rama _release_ de _develop_. Esta rama tendrá el nombre de _release/1.0.0_, y estos cambiarán de la forma que si se genera una nueva versión de lanzamiento aumente la _X_ (2.0.0), o si se corrigen _bugs_ menores (2.0.1) o errores importantes (2.1.0). Tras tener la rama _release/X.Y.Z_, correctamente revisada y preparada, se hace una _pull request_ de la rama de _release_ a _master_, donde se encuentra el código en producción, y se acepta, _mergeando_ la rama de _release_ a _master_. 

### **8.2 Despliegue**

El despliegue en nuestro proyecto se realiza en la rama develop-heroku, cuando aparece una release, es decir, develop llega a una versión de lanzamiento, develop se mergea a las tres ramas auxiliares para gestionar integración continua, docker y heroku.

Para este caso, develop-heroku, como ha habido antes un deploy exitoso donde funciona heroku completamente probado, al hacerse cambios en la rama que gestiona el deploy bastará con hacer:

_**git push heroku develop-heroku:master**_

Esto forzará el re-despliegue y se podrá acceder a la aplicación correctamente desplegada si no hay errores, en el mejor de los casos.

### **8.3 Entregas**

La unión de _release_ con _master_ siempre llevará un versionado para controlar las versiones en producción y sus correcciones.

Para el entregable de documentación se realizará una revisión grupal de todos los puntos, viendo que se cumplen los mínimos y está en general lo mejor posible.

Para identificar los entregables utilizaremos la típica nomenclatura de _X.Y.Z_, donde en la _X_ observaremos _major changes_, en la _Y_ observaremos los _minor changes_, y la _Z_ se usará para parches menores que no sean considerados ni _increments_.

Esta nomenclatura se usarán en las ramas _release_ y en el versionado de _github_ asociado a la rama _master_.

## **Ejercicio de propuesta de cambio**

En este apartado se detallarán los pasos necesarios para llevar a cabo de manera correcta un cambio en el proyecto. Para ello, analizaremos una [tarea real ](https://github.com/decide-single-chullo/decide/issues/12) ya existente en el proyecto: poder crear un censo a partir de un _csv_.

![image](https://user-images.githubusercontent.com/72545577/148647792-a014480a-2c05-4dc9-8ee3-2c01bf57aa94.png)

En primer lugar, uno de los miembros del equipo accede al panel de _Issues_ del repositorio y pulsa el botón de crear _issue_:

![image](https://user-images.githubusercontent.com/72545577/148647826-944bff73-456e-4ccc-a49c-c0ee7cf69b75.png)

Aquí se crea la tarea según la plantilla que se encuentra en el apartado **Gestión de incidencias**, se añaden las etiquetas y los asignados pertinentes: 

![image](https://user-images.githubusercontent.com/72545577/148647877-47e2cf98-6d92-4a08-9e4e-ea7e9afb5f31.png)

A continuación, uno de los asignados de la tarea, encargado de desarrollarla, clona el repositorio en local: 

`git clone https://github.com/decide-single-chullo`

Y creamos una rama con el formato descrito en el apartado **Visión global del proceso de desarrollo**, a partir de _develop_ con los comandos:

`git checkout devevelop`

`git checkout -b "feature/12"`

A continuación se usará _VScode_ para editar el código del proyecto lo necesario para llevar a cabo el incremento. Se realizarán pruebas informales y crearán _tests_ pertinentes para cerciorarnos de que el cambio en la aplicación se efectúa de manera correcta y sin afectar a los demás módulos. Para ejecutar los _tests_ del proyecto se usa el comando:

`./manage.py test`

Después de haber pasado los _tests_ y comprobado que tanto el cambio como la aplicación en general funcionan correctamente, pasamos a subir el cambio al repositorio con los comandos. Para ello, primero miramos los distintos cambios que hemos realizado en los documentos y seleccionamos aquellos archivos que realmente queremos subir, pera no subir archivos de configuración o migraciones de _Django_:

`git status` para ver los cambios que hemos realizado.

`git add nombre_del_archivo` para poner un archivo en _stage_.

`git commit -m "feature: Implementación de importación de censo desde csv" -m "Se ha implementado la funcionalidad para importar censos desde un archivo _csv_. El formato del archivo debe ser: primera columna, id de la votación, segunda columna, id del votante. Cada fila es un nuevo censo. Se permite la duplicación de censos mediante la importación, se abordara el problema mas adelante. Issue#12."` para subir los cambios al repositorio local.

`git push` para subir los cambios al repositorio remoto.

A continuación, la persona que ha desarrollado la tarea, cierra la _issue_ correspondiente y abre la pestaña de _pull request_ del repositorio en _github_ y  crea una _pull request_ desde la rama en la que ha estado trabajando hasta _develop_, explicando a su vez todos los cambios que lleva dicha _pull request_:

![image](https://user-images.githubusercontent.com/72545577/148647950-97dfe046-b485-4920-a528-74c5d57883cf.png)

Luego, el otro asignado de la tarea en el tablero es el encargado de revisar la tarea y que tanto el incremento como la aplicación en general funcionan correctamente. Después de haberlo comprobado, pone un comentario en la _pull request_, la confirma y se lleva a cabo el _merge_ a _develop_. Por último, el encargado de la revisión de la tarea se encarga también de cerrar la tarea.

## **Conclusiones y trabajo futuro**
Nos gustaría destacar el uso de _git_, que aunque al principio nos costase y no estuviéramos acostumbrados a utilizarlo desde la consola. A medida que hemos avanzado en el proyecto ha sido muy útil el uso, para por ejemplo cambiar de rama, clonar el repositorio, arreglar _commits_ y recuperar versiones de _commits_ anteriores.

Respecto, al trabajo dentro del grupo hemos seguido el _pair programming_, que consistía en que un miembro de la pareja realizaba el incremento/incidencia y el otro miembro del grupo la revisaba, ya que es un modo que hemos utilizado en otras asignaturas y que nos ha resultado muy útil y fácil de aplicar.

Creemos que el hecho de haber trabajo con un _framework_, como es _Django_, poco visto en la carrera, hubiera sido beneficioso para agilizar nuestro trabajo, el haber tenido una clase en la que se nos explicase un poco su funcionamiento. Esto habría hecho que le hubiéramos tenido que dedicar algo menos a investigar y habernos dedicado más tiempo a la gestión de la configuración y a la integración continua que creemos lo más importante de la asignatura.

Por ultimo, nos gustaría destacar, la utilidad de esta asignatura. Ya que es algo diferente con respecto a las otras asignaturas que cursamos durante la carrera y permite iniciarnos en otra rama de la informática, como es _DevOps_, es decir la gestión de la configuración.

Como posibles propuestas de mejora dentro de _Decide_:
- Unificar el botón de _Stop_ y _Tally_, ya que mayoritariamente cuando se para la votación se quiere hacer el recuento de esta.