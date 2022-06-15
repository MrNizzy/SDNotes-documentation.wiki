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

[Logo](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Logo.png?raw=true)

[PestañaLogin](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Login.png?raw=true)

[PestañaRegistronuevousuario](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Registrarse.png?raw=true)
 
[PestañaHome](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Principal.png?raw=true)

[PestañaNuevasasignaturasynotas](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/nuevaAsignaturaynotas.png?raw=true)

[PestañaAsignaturas](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/Notas.png?raw=true)

[PestañaPerfil](https://github.com/MrNizzy/SDNotes-documentation/blob/main/images/BarraDeslizante.png?raw=true)

**Mockups del software**

[Perfil](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/BarraDeslizante.png?raw=true)

[Home](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/Principal.png?raw=true)

[Iniciosesion](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/Iniciosesion.png?raw=true)

[Registrousuario](https://github.com/MrNizzy/SDNotes-documentation/blob/main/mockups-prototipo-funcional/Registrarse.png?raw=true)

# Alcance funcional del proyecto 

SDN agendará las notas, los pendientes universitarios (exámenes, exposiciones, tareas, etc.) y creará un muro de apuntes hechos por estudiantes de la Universidad del Valle (Univalle)

**Objetivo General:**
Desarrollar una aplicación móvil que le permita a la comunidad educativa de la Universidad del Valle registrar el horario, las asignaturas, actividades y eventos universitarios

**Objetivos específicos:**

* Analizar las horas específicas de las materias para generar el horario y disponibilidad de tiempo del estudiante
* Producir un aplicativo amigable, fácil de usar y con metáforas visuales para el entendimiento de la aplicación
* Proporcionar opciones para registrar notas, materias, actividades y eventos
* Organizar todo el entorno universitario en una aplicación, para tener a la mano todas las tareas o actividades por realizar en el semestre

**Recursos:**

* Equipo de trabajo para la creación de la aplicación (4 personas para distintos roles), 4 horas cada semana
* Computadoras(portátiles o escritorio) de cada integrante, para aportar cada semana en el proyecto
* Dinero para gastos en la aplicación y externos (800.000)

**Entregables**

* Actividades para cada miembro del equipo, 7 de marzo

Primera entrega del proyecto, fecha asignada por el profesor. La entrega consta de:
* a. Documento de diseño arquitectónico
* b. Documento de alcance funcional 	
* c. Documento de revisión del mercado si se quiere diseñar y construir una aplicación para aprovechar una oportunidad 
* d. Los artefactos que propone la metodología utilizada 
* e. Modelo relacional de base de datos
* f. Los Mockups de la GUI (Pencil Project, a mano o Balsamiq Mockups)

Segunda entrega del proyecto, la fecha de entrega es asignada por el profesor y esta tendrá como objetivo la demostración de un demo Live en Android superior a 7.0, además de su manual de usuario
