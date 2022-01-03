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

La aplicación de Innosoft está construida con React Native, version 0.64.3 y puede ejecutarse tanto en iOS como en Android, obteniendo los datos de la [API de Innosoft](https://github.com/Pingu-Developers/InnosoftAPI). Esta API RESTful expone los datos del backend de la web de Innosoft siguiendo la especificación OpenApi 3.0. El proyecto se ha generado inicialmente utilizando la herramienta oas-generator y el framework Express.js mediante hace llamadas a una API creada con el módulo [oas-generator](https://www.npmjs.com/package/oas-generator)

`// TODO`
`Hablar de la API Rest`
`Hablar de los diversos componentes y la estructura de carpetas del proyecto de React`
`Hablar también del CI?`
`Sistema de branching?`

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 

### Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega