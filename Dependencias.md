# Requerimientos de SDNotes
## Requerimientos funcionales
* El sistema permite el registro a los nuevos usuarios (Google)
* El sistema otorga a los nuevos usuarios una barra de desplazamiento para la configuración de su perfil (nombre usuario, icono, imagen, configuración de la cuenta, preferencias, acerca de, compartir, cerrar sesión)
* En caso de olvidar la contraseña usada para el inicio de sesión, el sistema permitirá cambiar la contraseña enviando notificación en el correo 
* El sistema permite al usuario, registrar nuevas asignaturas y notas, modificar y eliminar
* El sistema permite al usuario la creación de un horario, contando con una plantilla que puede personalizar(día, hora de inicio, hora de finalización)
* Se puede realizar, en caso de que el usuario lo requiera, cálculos rápidos de notas en la app (¿Cuánto le falta para pasar la materia?, ¿Qué calificaciones teniendo en cuenta los porcentajes me permiten pasar la materia?, etc.)
* Permite mostrar en la pantalla del celular el horario del estudiante de forma (horizontal o vertical)
* Si quiere podrá cambiar la asignatura de un día a otro solo seleccionándola con el mouse del PC o clic en pantalla del celular  

## Requerimientos no funcionales 
**Requerimientos de usabilidad**
* El usuario deberá ingresar en las notas solo valores enteros, doublé y flotantes, no aceptará cadena de texto, símbolos y caracteres especiales 
* El sistema no permitirá que a la hora del usuario registrar una asignatura, se coloquen símbolos solo acepta cadena de texto
* Los créditos de las asignaturas deben ser valores enteros, si se llegara a presentar un valor diferente el sistema no lo permitirá guardar dicho valor escrito
* El software cuenta con una interfaz sencilla y fácil de usar por cualquier usuario (no necesita entendimiento complejo del funcionamiento de la app)

**Requerimientos de portabilidad**
* El software puede ser compilado en diversas plataformas (Android, web)

**Requerimientos de fiabilidad**
* En cuanto al periodo en que puede trabajar este programa de software, contiene una base de datos bastante completa que no presentara fallos durante varias décadas
* El programa de software se mantendrá siempre con la actualizaciones más reciente para evitar los menores errores posibles en su uso 

**Requerimientos de eficiencia**
* El sistema maneja un tiempo de respuesta en tiempo real, permite al usuario realizar varias acciones a la vez sin ningún contratiempo
* El sistema permite la conexión al mismo  tiempo  de más de 100 usuarios


# Funcionalidades


# Diseño Arquitectónico
### Para el diseño arquitectónico se usó las herramientas tecnológicas “Inkscape” y “Figma”
**Prototipo de alta fidelidad**

![Logo](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Logo.png?raw=true) ![PestañaLogin](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Login.png?raw=true) ![PestañaRegistronuevousuario](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Registrarse.png?raw=true) ![PestañaHome](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Principal.png?raw=true) ![PestañaAsignaturas](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Notas.png?raw=true) ![PestañaPerfil](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/BarraDeslizante.png?raw=true) ![PestañaNuevasasignaturasynotas](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/nuevaAsignaturaynotas.png?raw=true)

## **Mockups del software**

![Perfil](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/BarraDeslizante.png?raw=true) ![Home](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/Principal.png?raw=true) ![Iniciosesion](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/Iniciosesion.png?raw=true) ![Registrousuario](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/Registrarse.png?raw=true)

# Alcance funcional del proyecto 

SDN agendará las notas, los pendientes universitarios (exámenes, exposiciones, tareas, etc.) y creará un muro de apuntes hechos por estudiantes de la Universidad del Valle (Univalle)

## **Objetivo General:**
Desarrollar una aplicación móvil que le permita a la comunidad educativa de la Universidad del Valle registrar el horario, las asignaturas, actividades y eventos universitarios

## **Objetivos específicos:**

* Analizar las horas específicas de las materias para generar el horario y disponibilidad de tiempo del estudiante
* Producir un aplicativo amigable, fácil de usar y con metáforas visuales para el entendimiento de la aplicación
* Proporcionar opciones para registrar notas, materias, actividades y eventos
* Organizar todo el entorno universitario en una aplicación, para tener a la mano todas las tareas o actividades por realizar en el semestre

## **Recursos:**

* Equipo de trabajo para la creación de la aplicación (4 personas para distintos roles), 4 horas cada semana
* Computadoras(portátiles o escritorio) de cada integrante, para aportar cada semana en el proyecto
* Dinero para gastos en la aplicación y externos (800.000)

## **Entregables**

* Actividades para cada miembro del equipo, 7 de marzo

Primera entrega del proyecto, fecha asignada por el profesor. La entrega consta de:
* a. Documento de diseño arquitectónico
* b. Documento de alcance funcional 	
* c. Documento de revisión del mercado si se quiere diseñar y construir una aplicación para aprovechar una oportunidad 
* d. Los artefactos que propone la metodología utilizada 
* e. Modelo relacional de base de datos
* f. Los Mockups de la GUI (Pencil Project, a mano o Balsamiq Mockups)

Segunda entrega del proyecto, la fecha de entrega es asignada por el profesor y esta tendrá como objetivo la demostración de un demo Live en Android superior a 7.0, además de su manual de usuario

# Revisión del mercado 

## ¿Se puede aprovechar esta idea para desarrollar una aplicación en la actualidad?

En el mercado actual tecnológico las aplicaciones para celulares están muy de moda en adolescentes, niños y personas adultas, una gran parte del sector de personas que usan aplicaciones, se debe a necesitar herramientas de organización académicas para los colegios, universidades, escuelas, instituciones de educación, etc. algunas de las aplicaciones más conocidas por los estudiantes son: “Student organizer”, “MyHomeWork”, “Student planner”, “OneDrive”, “Dropbox”, “Evernote”, “Time planner”, “Kindle”, etc. Basándonos en el número de descargas que estas tienen por año alrededor del mundo, se ve muy viable desarrollar una aplicación similar a estas, la diferencia se establece en las funcionalidades extras, interfaz, manejo de la app(si es agradable a la vista del usuario y fácil de usar), que nosotros ofrezcamos en el desarrollo de la app.

Un estudio realizado en el 2020 en todo el mundo asegura que alrededor de 67% de las personas utilizan un dispositivo móvil en su día a día, debido a varios factores el trabajo, los colegios u otros entornos que les demandan el uso de este, consideremos que en nuestros días la educación es la manera más usada para asegurar un futuro prometedor, realizando un estudio complejo en distintas páginas web, podemos afirmar que se encuentran hoy en día alrededor de 700000 millones de personas estudiando en alguna institución educativa y si consideramos que cerca del 90% de estos deben usar algún dispositivo móvil y necesariamente alguna aplicación académica para poder organizar sus respectivos datos, esta idea se puede aprovechar de muchas maneras por eso se considera una de las razones de nosotros para elegir y desarrollar a largo plazo la idea.

**Resultados referente a la investigación de la popularidad de implementar la idea**

![Imagen](https://user-images.githubusercontent.com/102494596/173990765-23deb8c3-8b35-40cc-b1df-c3dccae7abe0.png)

# Marco metodológico

### Mecanismos usados para el análisis del problema planteado:

* Se realizó en una reunión presencial, una lluvia de ideas para mirar el programa que se iba a escoger considerando la solución a resolver de un problema dado, en nuestro caso “aplicación de notas para estudiantes”. En aquella misma reunión se acordó el día y la hora para trabajar en el aplicativo y se determinaron las funcionalidades
* A la semana siguiente definimos roles, hicimos un bosquejo general del sistema y nos repartimos actividades
* Otro punto importante que se estableció durante las reuniones, fue tomarnos un corto periodo de tiempo antes de comenzar la hora de trabajo, para hablar de lo trabajado en la semana por persona o equipo de trabajo

### Explicación con puntos exactos usando el método Case: 

**Planificación:** Una herramienta indispensable para el trabajo de la documentación del proyecto fue “Google Docs”, Nos permite un trabajo continuo entre varias personas en línea, donde cada uno puede colocar pequeña o grande información respecto al proyecto en sí, al igual se usó la herramienta GitHub para compartir en tiempo real cambios realizada en el código, cambios hechos en la documentación, con su respectiva descripción y nombre del desarrollador que realizó dicho cambio. Una app necesaria para el intercambio de información acerca del proyecto utilizado fue “Slack”

**Análisis:** Las herramientas que se emplearon para el análisis del problema a abordar, varían según el entorno a aplicar, algunas de estas son: “información adicional investigativa”, “lluvia de ideas”, “bosquejo en tablero”, “pensamiento libre”, “árbol del problema”

**Diseño:** Aquí se dispuso de la aplicación “Inkscape” y “Figma”, esta nos permitió realizar un prototipo esencial del sistema donde se puede observar las diferentes ventanas previstas para este como son: “Login”, “Nuevo usuario”, “Cálculos de Notas”, “Asignaturas”, “Creación de nuevas Notas y Asignaturas”, “Barra de desplazamiento(Perfil)”

**Implementación:** Para desarrollar la app que satisfaga el problema abordado, se desarrolló en un lenguaje adaptable a las necesidades tanto de programación, como la interfaz mostrada al usuario. Flutter fue el entorno de desarrollo que se estableció para mostrar los cambios que se iban realizando en el programa en tiempo real(pantalla), mientras que el lenguaje usado proviene del mismo entorno de desarrollo para este caso (Dart)

**Pruebas:** En el momento en que se presentaba la opción de realizar una de las pruebas en el proyecto, se realizaba la prueba para ver si los resultados obtenidos eran los esperados, esto evitaba tener errores en un futuro cercano en la creación de todo el código(especificación más detallada en el plan de pruebas)

# Metodología

**Metodología Mobile-d:** La utilizamos debido a que somos un equipo pequeño, cada uno conoce las debilidades y fuerzas de los integrantes, además esta sirve para desarrollar aplicaciones y responde bien a los cambios que se puedan dar durante la implementación del proyecto. Permite interactuar constantemente entre el equipo de trabajo con el cliente, así como de responder rápidamente a los cambios que se puedan producir durante la etapa de desarrollo del proyecto, permitiendo la reducción de tiempos de producción.

### Razones por las que se selecciono la metodología Mobile-d

* está subdividida en 5 fases específicas, lo que nos permite un desarrollo de manera fácil, específica y rápida
* cada fase específica contiene una breve explicación y ejemplos que me permiten entender cómo abarcar cada punto 
* es fácil de entender y desarrollar, en caso de equipos pequeños de trabajo es la mejor opción

**Nota: El sistema de puntuación(evaluación) será numérico en un rango de: 1-3, dónde 3 es el primero, 2 el segundo y 1 es la mínima calificación(último)**

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-026bd01e-7fff-50d4-0903-11b38ac1040c"><div dir="ltr" style="margin-left:0pt;" align="left">

Criterios de selección | Mobile-d | Hybrid Methodology Design | Mobile Development Process Spiral
-- | -- | -- | --
Google trends | 3 | 1 | 2
Google scholar | 1 | 3 | 2
Documentación | 2 | 3 | 1
Certificación | 2 | 2 | 1
Training | 3 | 2 | 1
Comunidades | 3 | 1 | 2
Presencia empresarial | 2 | 2 | 3
Proyectos de software | 3 | 2 | 1
Puntuaciones totales | 19 | 16 | 13

</div></b><!--EndFragment-->
</body>
</html>

Se puede observar en la correspondiente tabla que las puntuaciones dadas respecto a las metodologías varían de acuerdo al entorno pedido, en el primer criterio de presencia en internet podemos observar que muchas personas alrededor del mundo en los últimos cinco años buscan Mobile-d en contrario con Google scholar dónde las búsquedas se minimizan y así los resultados de este varían en los criterios posteriores en los diferentes buscadores usados igual que en las otras dos metodologías, para nuestro caso como se puede ver es mejor el uso de la metodología Mobile-d, ya que los criterios expuesto en las diferentes categorías que se presentan se acomodan más a nuestras necesidades.

# Modelos y Recursos

### Modelo relacional de base de datos 

![base-datos](https://github.com/MrNizzy/SDNotes-documentation/blob/main/Diagramas-Proyecto/Basedatos.png?raw=true)

# Prototipo de baja fidelidad de las ideas y funcionalidades de la App

**Cálculos rápidos**
   
1. Asignaturas 
   * Créditos (Total por periodo y créditos por asignatura) 
2. Periodos/cortes académicos. 
   * Categorías de notas. 
   * Reglas para categorías. 
       1. Mejor nota. 
       2. Adicionar valor a una nota. 
       3. Promedio entre notas. 
   * Importar períodos para cálculos rápidos de asignaturas y que se permita exportar los datos guardados. 
   * Nombres de etiqueta para las notas. 
   * No exceder el cien por ciento de la nota. 

![baja fidelidad](https://github.com/MrNizzy/SDNotes-documentation/blob/main/prototipos-baja-fidelidad/Aspectoglobal.png?raw=true)

![SDNotes](https://github.com/MrNizzy/SDNotes-documentation/blob/main/prototipos-baja-fidelidad/Calculosrapidosyporcentajes.png?raw=true)

**Rol de cada integrante del grupo de trabajo**

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-20a71ae8-7fff-f971-7156-80a1e00f66ce"><div dir="ltr" style="margin-left:0pt;" align="left">

ROL (en que se enfocó del proyecto) | Nombre del estudiante
-- | --
StakeHolder | Edwin Burgos, Brallan Hernández, Luis Marín, David Ospina
Front-End | Edwin Burgos, Brallan Hernández, Luis Marín
Back-End | Brallan Hernández, David Ospina
Documentation | Edwin Burgos, Luis Marín
Check | Edwin Burgos, Brallan Hernández, Luis Marín, David Ospina

</div></b><!--EndFragment-->
</body>
</html>

# Planificación del uso metodológico 

![um1](https://github.com/MrNizzy/SDNotes-documentation/blob/main/Planificaci%C3%B3n-uso-metodol%C3%B3gico/Rol.png?raw=true)

![um2](https://github.com/MrNizzy/SDNotes-documentation/blob/main/Planificaci%C3%B3n-uso-metodol%C3%B3gico/tiempo,actividades.png?raw=true)

# Diagramas

Se uso el programa web "diagrams.net" para la realización del diagrama de casos de uso, diagrama entidad-relacion y diagrama de clase 

**Diagrama entidad-relacion**  

![Entidad-relacion](https://github.com/MrNizzy/SDNotes-documentation/blob/main/Diagramas-Proyecto/Entidad-Relacion.png?raw=true)

**Diagrama caso de uso**

![Entidad-relacion](https://github.com/MrNizzy/SDNotes-documentation/blob/main/Diagramas-Proyecto/Casouso.png?raw=true)

**Diagrama de clase**

![Entidad-relacion](https://github.com/MrNizzy/SDNotes-documentation/blob/main/Diagramas-Proyecto/Clase.png?raw=true)

# Plan de pruebas 

**Objetivo:** Tiene como objetivo orientar el esfuerzo de pruebas a realizar a los distintos software creados, identificando y detallando las pruebas más importantes realizadas para que el equipo de desarrollo pueda enfocarse en la ejecución del programa guiándose de puntos ya establecidos convenientes en el desarrollo del software y pueda responder de forma adecuada a los cambios que vaya teniendo el proyecto.

Niveles de pruebas que se tendrán en cuenta durante el desarrollo de la App, cumpliendo el objetivo correspondiente a cada fase de prueba para evitar errores o fallas que se pudieran presentar en un futuro en la parte lógica del código o en la parte de interfaz.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-876847ac-7fff-4354-30a5-647d4862431c"><div dir="ltr" style="margin-left:0pt;" align="left">

Prueba | Objetivo | Participantes | Ambiente | Método
-- | -- | -- | -- | --
Unitario | Detectar los errores que se puedan presentar en los datos correspondientes al programa o  los errores en el algoritmo | Programadores | Desarrollo | caja blanca(funciones internas)

Integración | Detectar los posibles errores que se presenten en las interfaces y posibles errores en la relación entre componentes del sistema | Programadores | Desarrollo | caja blanca (funciones internas)
-- | -- | -- | -- | --

Unitario | Detectar errores durante la construcción y definición de requerimientos | Analistas | Desarrollo | caja blanca (funciones internas)
-- | -- | -- | -- | --

Aceptación | Detectar las posibles fallas en la implementación del sistema | Analistas | Productivo | Funcional
-- | -- | -- | -- | --

</div></b><!--EndFragment-->
</body>
</html>

**Nivel de prueba (Unitario)**

1. ¿Qué hay que probar? 

R// Se probará el programa de software 

2. ¿Qué se va a probar? 

R// Se probará si el programa presenta errores en el momento de usar datos pertinentes a este o en el algoritmo lógico

3. ¿Cómo se va a probar? 

R// Los programadores del equipo de trabajo se encargaran de hacer un análisis profundo sobre las funciones internas de un módulo

4. ¿Cuándo vas a probar? 

R// Al momento de terminar una funcionalidad nueva, crear restricción a algún método o agregar una acción que debe realizar el programa

5. Criterios de comienzo 

Datos

6. Criterios de finalización 

el correcto funcionamiento de todas las funciones internas que abarquen el programa

7. Entorno 

R// desarrollo

8. Riesgos 

R//
   * Se puede presentar al momento de la evaluación de errores posibles en los datos, que el determinado tipo de dato establecido a una variable no concuerde con la necesidad del usuario o produzca redundancia al no haber manejado los límites correctos
   * Al momento de la evaluación de errores posibles en el algoritmo, se puede presentar un llamado erróneo a una función método, así mismo puede ocurrir un error en el main a la hora de crear el objeto correspondiente a un método que  se quiere incluir en este espacio 

9. Revisión y aprobación

aprobado  

**Nivel de prueba (Integración)**

1. ¿Qué hay que probar? 

R// Se probará el programa de software 

2. ¿Qué se va a probar? 

R// Se probará si la interfaz del programa presenta errores en su funcionamiento y relación entre los componentes del sistema

3. ¿Cómo se va a probar? 

R// Los programadores del equipo de trabajo se encargaran de hacer un análisis profundo observando si las tareas que debe hacer la interfaz funcionan correctamente 

4. ¿Cuándo vas a probar? 

R// Al momento de terminar la creación de una nueva tarea, se debe probar su funcionamiento en el programa, y si cumple con lo establecido anteriormente hecho por el programador

5. Criterios de comienzo 

componente del sistema

6. Criterios de finalización 

módulo  que funcione como lo esperado por el programador

7. Entorno 

R// desarrollo

8. Riesgos 

R//
   * Se puede presentar al momento de seleccionar una de las opciones creadas, que en la interfaz no funcione correctamente todos sus módulos 
   * Los módulos pueden llegar a llegar a presentar errores a la hora de realizar la relación entre ellos

9. Revisión y aprobación

Aprobado

**Nivel de prueba (Unitario)**

1. ¿Qué hay que probar? 

R// Se probará el programa de software 

2. ¿Qué se va a probar? 

R// Se probará si el programa se adecua a los requerimientos establecidos antes del comienzo de la creación del software 

3. ¿Cómo se va a probar? 

R// Los programadores del equipo de trabajo se encargaran de hacer un análisis si los requerimientos propuestos se cumplen durante la ejecución del software
 
4. ¿Cuándo vas a probar? 

R// Se establecerán fechas específicas para probar poco a poco si el software cumple con los requerimientos hasta el momento establecidos y al final se hará un análisis global si el programa terminado cumple con todos los requerimientos creados

5. Criterios de comienzo 

Clasificación de los requerimientos(Funcionales y no Funcionales)

6. Criterios de finalización 

Verificación de los requerimientos cumplidos

7. Entorno 

R// desarrollo

8. Riesgos 

R//
   * Se puede presentar al momento de la creación de los requerimientos redundancia en estos, o fallos en su especificación
   * Al momento de verificar, si el software no cumple con los requerimientos puede presentarse en el software fallos o incoherencias al no haber leído y entendido correctamente lo que quiere afirmar cada requerimiento

9. Revisión y aprobación

Aprobado

**Nivel de prueba (Aceptación)**

1. ¿Qué hay que probar? 

R// Se probará el programa de software 

2. ¿Qué se va a probar? 

R// Se probará si el programa presenta errores a la hora de su ejecución evaluando todos los aspectos y resultados posibles en el programa  

3. ¿Cómo se va a probar? 

R// Los programadores del equipo de trabajo se encargaran de hacer un análisis adecuado sobre toda la implementación en base al software 

4. ¿Cuándo vas a probar? 

R// Al momento de que se termine de ingresar los datos pedidos y selecciona la acción a realizar, se ejecutará para verificar si los resultados son los esperados

5. Criterios de comienzo 

Prototipo creado en base a las ideas del grupo de trabajo

6. Criterios de finalización 

Software que se encargue de enviar los resultados esperados al  usuario final

7. Entorno 

R// Productivo

8. Riesgos 

R//
  * Se puede presentar al momento de la ejecución que el resultado arrojado por el software no sea el adecuado para lo pedido por el usuario 
  * Un riesgo posible y que se puede presentar a la hora de la ejecución del software es que no se muestre en pantalla la interfaz y solo muestre la pantalla en negro 

9. Revisión y aprobación

Aprobado



































