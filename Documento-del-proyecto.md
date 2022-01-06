# innosoft-calendar
- Grupo 2
- Curso escolar: 2021/2022
- Asignatura: Evolución y gestión de la configuración

## Miembros del equipo (en orden alfabético según apellido): escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación)

| Miembro  |  Implicación |
|---|---|
| [Atienza Carretero, Carlos](https://github.com/carlosatyca)  |  10 |
| [Galera Barrera, Tomás](https://github.com/tomgalbar)  | 10  |
| [Pérez Ruiz, Lucas](https://github.com/lucasperezweb)  | 10  |
| [Rondán Domínguez, Borja](https://github.com/borjar20)  | 10  |
| [Santisteban Corchos, Alejandro](https://github.com/alesancor1)  | 10  |

## Enlaces de interés:
- [Repositorio de código](https://github.com/Pingu-Developers/InnosoftApp)
- [Repositorio de la API](https://github.com/Pingu-Developers/InnosoftAPI)
- [Sistema desplegado (APK)](https://github.com/Pingu-Developers/InnosoftApp/releases)

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Atienza Carretero, Carlos](https://github.com/carlosatyca) | HH | XX | YY | ZZ | II | Descripción breve 
[Galera Barrera, Tomás](https://github.com/tomgalbar) | HH | XX | YY | ZZ | II | Descripción breve 
[Pérez Ruiz, Lucas](https://github.com/lucasperezweb) | HH | XX | YY | ZZ | II | Descripción breve 
[Rondán Domínguez, Borja](https://github.com/borjar20) | HH | XX | YY | ZZ | II | Descripción breve 
[Santisteban Corchos, Alejandro](https://github.com/alesancor1) | HH | XX | YY | ZZ | II | Descripción breve 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
No procede.

## Resumen ejecutivo (800 palabras aproximadamente)
`Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información`

Este proyecto consiste en una aplicación móvil para iOS y Android donde los usuarios pueden acceder a toda la información relevante sobre las Jornadas Innosoft, obteniendo los datos de su página web (hecha con Wordpress). La app dispone de un menú lateral desplegable que consta de diversas secciones:

- **Inicio**: Esta es la sección principal, en ella se explica la funcionalidad de la aplicación a los usuarios, con una interfaz amigable. Además, en caso de que fuese necesario, los organizadores tienen la posibilidad de modificar esta vista y publicar mensajes de especial importancia.

- **Noticias**: En esta sección aparecen todas las noticias acerca de las jornadas que hayan sido publicadas en la web.

- **Programa**: Aquí aparece un calendario con toda la programación de las jornadas y sus detalles. Podemos encontrar tanto las ponencias que se celebran este año, como las de ediciones anteriores. Para cada ponencia que haya programada, se puede ver la fecha de celebración, la sala de la ETSII en la que se celebra y el ponente.

- **Ponentes**: En esta sección aparecen todos los ponentes de las jornadas y detalles acerca de su vida profesional. 

- **Sobre nosotros**: Aquí podemos acceder a toda la información sobre el equipo que organiza las Jornadas Innosoft. También nos permite contactar con ellos por los distintos canales y redes sociales, y así estar al día de las novedades. Además, contiene una subsección donde aparecen detalles sobre como llegar al lugar de celebración de las Jornadas, mostrando las líneas y paradas de los autobuses de TUSSAM, del Consorcio de transporte metropolitano, de los trenes cercanías, así como las estaciones de SEVICI cercanas. 

- **Chat**: La aplicación también dispone de un chat, donde los usuarios solo necesitarán introducir un alias, sin necesidad de iniciar sesión. La finalidad de este chat es facilitar a los ponentes la comunicación con el público durante sus ponencias, pudiendo realizar consultas a los oyentes y fomentando el debate. Para llevar a cabo esta tarea, se ha elaborado un sistema de salas donde el usuario, tras introducir su alias, deberá insertar inmediatamente después un código (cedido por el ponente), para conectarse a la sala correspondiente. Además, se dispone de una sala general, donde los usuarios podrán comunicarse entre sí.

### Descripción del sistema (1.500 palabras aproximadamente)
`se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. `

La aplicación de Innosoft tiene como finalidad enriquecer la experiencia de los asistentes a las Jornadas, facilitando su acceso a la información sobre las estas.

El frontend de la app está construido con React Native (version 0.64.3) y puede ejecutarse tanto en iOS como en Android.

El backend de la aplicación consta de una API RESTful que conecta con la base de datos de la web de Wordpress de Innosoft, y ha sido desarrollada con el framework Express.js de Node, siguiendo la especificación OpenApi 3.0. Además, utiliza tecnología WebSocket, destinado principalmente para el chat de la aplicación donde se intercambian mensajes a tiempo real.

A continuación se muestra un esquema sobre la arquitectura de la aplicación:

![](https://westeurope1-mediap.svc.ms/transform/thumbnail?provider=spo&inputFormat=png&cs=fFNQTw&docid=https%3A%2F%2Fuses0.sharepoint.com%3A443%2F_api%2Fv2.0%2Fdrives%2Fb!RHqBiiXkqEKKMQ9hzfQhwJdUjJhQxcNIpg_AoKxZkIVHyhw2gbVHQYJf7K8I2BJO%2Fitems%2F01HXNCTNGOKZLY7QMSEJDYCSTRVRN6CXYN%3Fversion%3DPublished&access_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJhdWQiOiIwMDAwMDAwMy0wMDAwLTBmZjEtY2UwMC0wMDAwMDAwMDAwMDAvdXNlczAuc2hhcmVwb2ludC5jb21AZWY0YTY4NGUtODFiNS00OTFjLWE5OGUtYzdiMzFiZTZjNDY5IiwiaXNzIjoiMDAwMDAwMDMtMDAwMC0wZmYxLWNlMDAtMDAwMDAwMDAwMDAwIiwibmJmIjoiMTY0MTQ5MjAwMCIsImV4cCI6IjE2NDE1MTM2MDAiLCJlbmRwb2ludHVybCI6IjZkaTdUWHpyZWI3Z2F6U0swK2puSFZrdEF6Tk5XMlBraWlTNEFHL3BhRnM9IiwiZW5kcG9pbnR1cmxMZW5ndGgiOiIxMTIiLCJpc2xvb3BiYWNrIjoiVHJ1ZSIsInZlciI6Imhhc2hlZHByb29mdG9rZW4iLCJzaXRlaWQiOiJPR0U0TVRkaE5EUXRaVFF5TlMwME1tRTRMVGhoTXpFdE1HWTJNV05rWmpReU1XTXciLCJzaWduaW5fc3RhdGUiOiJbXCJrbXNpXCJdIiwibmFtZWlkIjoiMCMuZnxtZW1iZXJzaGlwfGx1Y3BlcnJ1aUBhbHVtLnVzLmVzIiwibmlpIjoibWljcm9zb2Z0LnNoYXJlcG9pbnQiLCJpc3VzZXIiOiJ0cnVlIiwiY2FjaGVrZXkiOiIwaC5mfG1lbWJlcnNoaXB8MTAwMzIwMDAzZDA5MDAzN0BsaXZlLmNvbSIsInNlc3Npb25pZCI6ImQyZDc5YTJmLWE1MWMtNDIzMy05YTdhLWU3MjcwN2FjZDRjMyIsInR0IjoiMCIsInVzZVBlcnNpc3RlbnRDb29raWUiOiIzIiwiaXBhZGRyIjoiNS4xNTQuNy4xODUifQ.NE1wVWV3dXFwV1NHRCtUWFZaa0hEV1M2MkJmYzRaN0p3cEZDdCtKcHUvQT0&cTag=%22c%3A%7B8F5756CE-92C1-4722-814A-71AC5BE15F0D%7D%2C2%22&encodeFailures=1&width=811&height=332&srcWidth=811&srcHeight=332)

Como podemos ver, todo el entorno de backend está desplegado en un contenedor de Docker.


A continuación, se muestra la estructura de carpetas del código fuente de React: 
```
├── assets
├── builds
├── components
├── MyDrawers
└── views
```
- assets: En esta carpeta se almacenan todos los recursos estáticos que se utilizan en la app. Principalmente imágenes, logos e iconos. Está dividido en sub carpetas, una por cada sección que aparece en el menú de la App.

- builds: Aquí se almacenan las aplicaciones ya empaquetadas para instalarlas en cualquier teléfono Android o iOS.

- components: Aquí se almacenan componentes de React que son usados en la App.

- MyDrawers: Almacena los componentes relacionados con el menú de la aplicación. Si se desea añadir una nueva sección al menú, se debe configurar aquí.

- views: Aquí se recojen todas las vistas de la App.

`// TODO`
`Hablar de la API Rest`
`Hablar de los diversos componentes y la estructura de carpetas del proyecto de React`
`Hablar también del CI?`
`Sistema de branching?`

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
`debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.`
 
Nuestro proyecto ha consistido en el desarrollo de una aplicación móvil que se basa en la tecnología React Native. Junto a esto, también se ha desarrollado una API de apoyo, usando la herramienta OAS-Generator y el framework Express.js ,  de la cual se obtiene toda la información que se usa en la aplicación móvil, además de que hace uso de Sockets para permitir la comunicación en tiempo real entre personas que se encuentran en el chat. Es por lo cual que es necesario la instalación de las siguientes herramientas para que el proyecto funcione de manera correcta:


1. [Node.js](https://nodejs.org/es/download/). Se ha usado la versión 16.13.0. Es el entorno de tiempo de ejecución JavaScript que se ha usado para ejecutar el código desarrollado. 

2. **Expo + React Native**. Se ha usado la versión 44.0.0 de Expo. Cuyo fin es permitirnos ejecutar localmente la aplicación para así divisar los cambios e implementaciones de manera más rápida y cómoda que se vayan realizando localmente. 
Se ha usado su CLI y el comando para su instalación es `npm install --global expo-cli`.<br /> 
    Por otra parte, se ha utilizado junto a React Native ya que es una librería JavaScript que nos permite crear aplicaciones compatibles tanto en 
    Android como iOS, en concreto se ha utilizado la versión 0.64.3.

4. [Visual Studio Code](https://code.visualstudio.com/download). Se ha usado la versión 1.63.2. Se recomienda que para trabajar con el código de la aplicación se utilice este editor de código, dado que a partir de las extensiones que tiene, nos facilita la construcción del código. 

5. [Docker](https://www.docker.com/products/docker-desktop). Se ha utilizado la versión 20.10.11. A través de Docker se nos permite automatizar el despliegue de aplicaciones creando contenedores, en nuestro proyecto se ha usado para poder desplegar mediante contenedores los servicios que ofrece la API (obtención de ponentes, noticias, eventos y comunicación en tiempo real en el chat) desarrollada, para poder hacer uso de los servicios de esta de manera local, aunque posteriormente se desplegó el propio Docker de la API en un servidor Azure que poseía un compañero.

***
Así que, definido el entorno de desarrollo necesario para nuestro proyecto, se realizará una guía para arrancar el proyecto.

1. Una vez que se han instalado las versiones especificadas para cada herramienta, abrimos Visual Studio Code.
   * Importamos el proyecto de la aplicación móvil mediante: `git clone https://github.com/Pingu-Developers/InnosoftApp.git`
   * Ejecutamos el siguiente comando en la terminal de Visual: `npm install –legacy-peer-deps`

2. En este paso tendremos dos opciones para desplegar la API o bien de manera local haciendo uso de un contenedor Docker **(2.1)** o bien hacer uso de la dirección del servidor Azure **(2.2)** en la cual se encuentra desplegado el mismo contenedor Docker.

   2.1. Desplegar de manera local la API con Docker.
    * Importamos la API usada mediante: `git clone https://github.com/Pingu-Developers/InnosoftAPI.git`
    * Accedemos a la carpeta _/tests_ y ejecutamos el siguiente comando: `docker-compose -f Docker-compose-e2e.yaml up .`
      Así creamos el contenedor Docker a partir del archivo docker-compse-e2e.yaml y ya tendremos desplegado el contenedor de manera local.
    * Modificaremos el archivo .env del proyecto de la aplicación móvil así que cambiaremos el valor de las variables **_API_HOST_** y **_API_PORT_** por la IP de nuestro ordenador y por el puerto 5000 respectivamente.

   2.2. El proyecto por defecto tiene especificado en el archivo .env la dirección y puerto del servidor Azure así que no será necesario realizar ninguna modificación.

3. Descargamos la aplicación Expo Go en nuestro dispositivo móvil [ANDROID](https://play.google.com/store/apps/details?id=host.exp.exponent&hl=es&gl=US) o [iOS](https://apps.apple.com/es/app/expo-go/id982107779).

4. Ahora procedemos a arrancar el proyecto mediante el comando `npm run start` y se nos abrirá una pestaña en el navegador en la cual se muestra un 
   código QR, que escanearemos con la cámara de nuestro móvil y posteriormente se abrirá la aplicación en el dispositvo.

5. En este punto ya tendremos todo lo necesario para trabajar en nuestro proyecto y observar los cambios que realicemos en el código directamente en 
   nuestro dispositivo.

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega