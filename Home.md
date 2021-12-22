# Gestión de pacientes con enfermedades infectocontagiosas

Enunciado : [Gestión de pacientes con enfermedades infectocontagiosas](https://campusvirtual.uclm.es/mod/resource/view.php?id=458573)

## PUD:
### Especificación de requisitos y CDU
Estos son los requisitos funcionales encontrados por el equipo:
* **REQ1** (Poder actualizar BBDD)
* **REQ2** (Generar campañas preventivas)
* **REQ3** (Hacer inventario de las campañas realizadas)
* **REQ4** (Hacer catalogación de las campañas realizadas)
* **REQ5** (Registrar estados de salud de las personas)
* **REQ6** (Alertar allegados de enfermos o en cuarentena)
* **REQ7** (Registrar las previsiones de aprovisionamiento)
* **REQ8** (Acceder a la información personal de la ciudadanía)
* **REQ9** (Realización de estadísticas)

Aquí listamos la correspondencia de los requisitos con los CDU:
* CDU1 --> REQ1
* CDU2 --> REQ2, REQ3, REQ4
* CDU3 --> REQ5
* CDU4 --> REQ6
* CDU5 --> REQ8
* CDU6 --> REQ7
* CDU7 --> REQ9

Aquí hacemos una descripción de los CDU:

  - **CDU1** (Actualizar Base de Datos):  Es importante mantener no sólo la lista de enfermedades sino también los posibles síntomas que se pueden padecer, la temporalidad de las enfermedades, las posibles medicinas aprobadas por los Organismos Sanitarios a nivel regional y nacional, la posibilidad de confinamientos, y dado el caso, las posibles vacunas y campañas de vacunación a personas con distintos niveles de vulnerabilidad.

  - **CDU2** (Crear campañas informativas): El objetivo es llevar un inventariado y catalogación de las campañas realizadas, así como su coste, temporalidad y su efectividad, de modo que se puedan realizar estudios sobre el impacto de las enfermedades infectocontagiosas en la población castellano-manchega y en el tejido empresarial y económico.
  
  - **CDU3** (Registrar estado de salud de las personas): Una persona puede estar en uno de los siguientes estados: **Enferma** (si está actualmente o estuvo infectado con alguna de las enfermedades recogidas en la base de datos. Debe ser posible distinguir si no necesita confinamiento, o si necesita atención hospitalaria en distintos niveles), **Sano** (si no está infectado con ninguno de los patógenos identificados en la base de datos), **Sano pero en cuarentena** (si está sano, pero ha estado en contacto con alguno de los enfermos por alguna de las enfermedades infectocontagiosas.) y por ultimo, **Enfermo en cuarentena** si estando infectado por alguna de las enfermedades recogidas en las bases de datos, necesita cuarentena y cuánto tiempo. 
 
  - **CDU4** (Avisar del estado de los enfermos en cuarentena): En caso de que una persona esté enferma, o esté en cuarentena por contacto con un sospechoso de enfermedad, es necesario registrar tanto su estado como la red de contactos que ha tenido para poder alertar a sus allegados convenientemente. 

  - **CDU5** (Acceder a la información de la ciudadanía): Con el objetivo de informar a los pacientes con un nivel de vulnerabilidad alto.

  - **CDU6** (Registrar previsiones de aprovisionamiento): Este plan de vacunación debe cubrir las pautas de vacunación recomendadas, incluyendo la aplicación de las diferentes dosis de acuerdo con las pautas establecidas por la organización mundial de la salud.
  
  - **CDU7** (Realización de estadísticas): Número de enfermedades y número de personas en cada uno de los estados indicados anteriormente, Número de enfermedades catalogadas, Número de campañas informativas realizadas por cada una de las enfermedades catalogadas, Evolución de las enfermedades a lo largo del tiempo, Estadísticas de vacunación por cada una de las enfermedades, Relación entre personas vacunadas y personas infectadas en un periodo de tiempo, Previsión de olas de contagio por cada una de las enfermedades por intervalos de tiempo
teniendo en cuenta la evolución de las enfermedades.

Más sobre los casos de uso -> [Diagrama CDU, Priorización e Iteraciones](https://github.com/PabloGarcia123/ISO2-2022-B05/wiki/Casos-de-uso-del-proyecto-:-Gesti%C3%B3n-de-pacientes-con-enfermedades-infectocontagiosas)

### Planificación:

_Nótese que la planificación que aparece aquí es la planificación inicial. Los cambios realizados a posteriori quedarán reflejados [aquí](https://github.com/PabloGarcia123/ISO2-2022-B05/wiki/Cambios-en-la-planificaci%C3%B3n)_

Para la realización de este proyecto hemos decidido utilizar el sistema monolítico con conexión a una base de datos. Esto ha sido debido a que el SESCAM quiere primero experimentar el funcionamiento de la aplicación en un centro y ver el rendimiento que le saca el personal a la misma, y si les convence nos pedirán que la desarrollemos con una arquitectura cliente-servidor para usarla a nivel nacional. 

Nuestra línea base de la arquitectura la constituyen los CDU 1 y 3. Esto viene explicado en la [priorización de los CDU](https://github.com/PabloGarcia123/ISO2-2022-B05/wiki/Casos-de-uso-del-proyecto-:-Gesti%C3%B3n-de-pacientes-con-enfermedades-infectocontagiosas#prioridad-alta).

Supuestos:
* Nuestras jornadas serían de 4 horas, y cada semana tiene 4 días, dando lugar a 16 horas semanales.
* Todos pueden realizar cualquier disciplina.
* Rendimiento y disponibilidad del 100%.
* Vamos a realizar un CDU por iteración.
* No se consideran festivos.
* Todas las tareas se pueden realizar en paralelo entre varias personas, y además varias tareas se pueden solapar en el tiempo.

_Nota: El CDU 6 que aparece aquí ha sido eliminado en cambios que se hicieron a posteriori a la planificación, pasando el CDU 7 a ser el 6 y el CDU 8 al 7._

![Tabla de esfuerzos inicial](https://user-images.githubusercontent.com/91192166/143679723-bcc35f84-e12d-49b7-9fed-d20b22715301.png)

A continuación se muestra la tabla para la planificación, cuya característica es que las iteraciones se pueden ir llevando a cabo en paralelo (como hemos indicado en los supuestos). Hemos decidido que se puedan llevar a cabo en paralelo porque la fecha de finalización es más temprana que haciendo de manera secuencial, resultado el coste el mismo.

_Nota: En la fase de Inicio incluimos la instalación de Maven y Git en Eclipse_

![Planificación principal inicial](https://user-images.githubusercontent.com/91192166/143680023-16aef972-1062-42cb-b54e-c804a08d66c6.png)

![Reparto 1](https://user-images.githubusercontent.com/91192166/143681992-9bd5b441-9908-4b9a-a1c2-d7aa2d91dac7.png)

Comentar unos detalles adicionales como que solo realizaremos commits al acabar una iteración (los encargados de realizar los commit pueden ser cualquier persona que esté encargada de realizar esa iteración) y que el progreso de las iteraciones irá quedando reflejado en sus respectivos issues.

Nuestro sueldo es de 30€/hora por persona, y nuestra jornada laboral es de 4 horas al día durante 4 días a la semana (Martes, Miércoles, Viernes y Sábado). En total da un resultado de 313 horas y 12390€ de presupuesto, ampliable a 14000€ en caso de algún fallo de planificación.

_Nota: Los costes las fases de inicio y transición no están hecho en base a lo que cobramos, sino que hemos cogido los costes fijos especificados en el enunciado_

Coste total del proyecto: 12390€

Horas empleadas en el proyecto: 361

Fecha de inicio del proyecto: Sábado, 20 de noviembre de 2021

## Gestión de la configuración
### Plan de gestión de la configuración
Nuestro plan de la gestión de la configuración consiste en describir las actividades de gestión 
de configuración software que deben ser llevadas a cabo durante el proceso de desarrollo del 
proyecto. Se definen tanto los productos que se pondrán bajo control de configuración como 
los procedimientos que deben ser seguidos por los integrantes del equipo de trabajo.

### Autoridad de gestión de configuración  
Pablo Garcia es el encargado de que las actividades de la gestión de la configuración 
sean planificadas y ejecutadas, también es administrador del repositorio Github donde 
haremos el branching.

### Línea base
La línea base de nuestro proyecto queda definida al obtener el producto mínimo viable.

### Mantenimiento de la línea base
Registrar y mantener todas las versiones.

### Semantic Versioning
Se va a adoptar un formato de estándar, major.minor.patch:
* Para cada clase hemos visualizado los errores que tendremos que solucionar en el 
patch, y en el minor las funcionalidades que tendrá cada clase, los cambios y 
adiciones que no rompen la compatibilidad de las dependencias.
* Los cambios y adiciones que rompen la compatibilidad incrementan el major, es decir 
los grandes cambios y mejoras en el software.

### Proceso de gestión de cambios
En este proceso aseguramos que la evolución del sistema sea un proceso gestionado en el 
que se da prioridad a los cambios más urgentes y rentables, siendo el CCB quien tiene que 
analizar los costes y beneficios de los cambios propuestos, evaluando el riesgo de no realizar 
los cambios o de realizarlos y propagarlos; y aprobando aquellos que sean viables y 
beneficiosos.

### Gestión de las versiones
Hacemos un seguimiento de las diferentes versiones de los componentes de software o 
elementos de configuración, y los sistemas donde se usan dichos componentes.

### Proceso de almacenamiento de incrementos y de versionado
Utilizaremos Git, donde tendremos acceso todos los miembros del equipo, además de Ismael Caballero (profesor de la asignatura), de esta forma podremos tener el proyecto y sus versiones almacenado todo en un repositorio, teniendo la facilidad de poder modificar una parte en particular un miembro del equipo, el resto tener la última versión actualizada en dicho repositorio, y así evitar problemas con las modificaciones. 
Esta forma de incremento y versionado la administramos en el repositorio mediante ramas 
(Branching).

### Branching
Como hemos comentado anteriormente, el objetivo que tratamos de alcanzar con el branching 
es evitar que nuestro trabajo entre en conflicto por colisiones. De esta manera podemos 
independizar las líneas de trabajo y luego fusionarlas. Nosotros hemos organizado el 
branching de la siguiente manera:
- Rama master: en ella siempre se encontrará el código listo para desplegar en el 
entorno de producción.
- 7 ramas feature (1 para cada iteración): Las nuevas características funcionales la 
vamos a desarrollar en ramas paralelas. Cuando completamos el desarrollo de la 
nueva característica se mezcla con la rama principal “master” para liberarla en la 
siguiente nueva versión. Crearemos 7 ramas, 1 por cada iteración que tenemos en 
nuestro proyecto:
   - [Iteración 1](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion1)
   - [Iteración 2](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion2)
   - [Iteración 3](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion3)
   - [Iteración 4](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion4)
   - [Iteración 5](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion5)
   - [Iteración 6](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion6)
   - [Iteración 7](https://github.com/PabloGarcia123/ISO2-2022-B05/tree/Iteracion7)

### Proceso de construcción del sistema 
Necesitamos crear un sistema ejecutable y completo, al compilar y vincular los 
componentes del sistema, librerías externas, archivos de configuración, etcétera. Vamos a 
utilizar la herramienta MAVEN para importar el proyecto, y así crear un sistema ejecutable. 
Anteriormente ya contamos que vamos a utilizar git para el sistema de gestión de versiones 
y también utilizaremos la herramienta Visual Paradigm, para los diagramas más 
importantes

### Gestión de liberaciones / entregas
Cuando se haya finalizado la iteración 7 se desplegará el software generado en la máquina del cliente, y en ese momento se generará la reléase entregable. Hemos estimado estas versiones para cada iteración:
- Iter1 → 0.4.3 (30/11)
- Iter2 → 0.2.6 (30/11)
- _Producto mínimo viable (30/11)_
- Iter3 → 0.3.4 (08/12)
- Iter4 → 0.2.2 (08/12)
- Iter5 → 0.2.3 (08/12)
- Iter6 → 0.4.3 (17/12)
- Iter7 → 0.7.5 (17/12)

**Producto mínimo viable** (30/11): El producto mínimo viable será una versión del producto 
con las características mínimas pero suficientes que permite determinar si se satisfacen los 
requisitos más importante de los clientes, por eso, consistirá en la línea base de la 
arquitectura, y, por lo tanto, su fecha será después de terminar la fase de elaboración.

**Release alpha** → 0.1 (17/12): Es la primera versión completa del programa, la cual es enviada 
a los verificadores para probarla. El producto aún es inestable, por lo que no está disponible 
para los clientes.

**Release beta** → 0.2 (20/12): Es la segunda versión completa del programa, que es posible que 
sea inestable pero útil para que sea considerada como una versión preliminar. Todas las 
características del código están completas y los errores encontrados durante el lanzamiento 
Alfa han sido corregidos.

**Release final** → 1.0 (27/12): Ya el producto preparado para 
publicarse como versión definitiva y comercializable.

## Calidad

* **Confidencialidad**: Debido a que estamos manejando información sensible (como lo es la información de los ciudadanos), pensamos que esta es una de las características de calidad más importantes. Para implementarla usaríamos un sistema de login de usuario y contraseña, para que solo el personal autorizado pueda acceder a dicha información.
* **Integridad**: Relacionado con la característica anterior, esta es una característica importante por lo mismo, que no se pueda modificar la información de los ciudadanos. La implementación se haría con el mismo sistema de login.
* **Recuperabilidad**: Al estar manejando grandes cantidades de información es importante que esa información no se pierda, sobre todo al ser tan importante como lo es si una persona está contagiada de covid o no. Para implementar esto tendríamos la información de la BBDD replicada en otras cuantas, para en caso de que caiga una el sistema pueda seguir funcionando con normalidad.

## Testing
* [Ejercicio 1](https://github.com/PabloGarcia123/ISO2-2021-Testing-P1.git)
* [Ejercicio 2](https://github.com/barchi24/Testing-Ejercicio2)
* [Ejercicio 3](https://github.com/CristianBalles6/Ejercicio3_B05_ISO2022) 