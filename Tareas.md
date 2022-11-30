## Tareas

### Contenidos

[1 - Crear tarea](#crear-tarea)

[2 - Crear horario](#crear-horario)

[3 - Indicar fechas y horas límite de las tareas](#fechas-limite)

[4 - Duración de las tareas](#duracion-de-las-tareas)

[5 - Listar las tareas](#listar-las-tareas)

[6 - Relacionar tareas](#relacionar-tareas)

[7 - Crear el calendario](#crear-el-calendario)

[8 - Buscador de días](#buscador-de-dias)

[9 - Priorizar tareas](#priorizar-tareas)

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="crear-tarea">1 - Crear tarea 📄 </h3>

Funcionalidad que permite al usuario crear una tarea en nuestro horario y calendario. 
Estas tareas tienen unas características que son: 

  - Nombre de la tarea 
  - Fecha y hora inicio de la tarea
  - Fecha y hora de finalización de la tarea
  - Descripción

Los campos de nombre y fecha de inicio de la tarea son obligatorios, el resto opcionales pero que se podrán introducir
con funciones que se explicarán mas adelante. 

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="crear-horario">2 - Crear horario 📅 </h3>
Con esta función los usuarios pueden crear un horario semanal, indicando los días que nos interesan (un día, varios, toda la semana). 
En el horario se pueden introducir tareas en los diferentes días, indicando sus nombres y la fecha de estas. El horario notifica a los usuarios del comienzo de una tarea y de la hora de finalización mediante avisos para que estos lleven al día sus labores. 

Del mismo modo, dentro del calendario se puede indicar cuanto tiempo se va a dedicar a cada tarea, permitiendo cambiar de una tarea a otra dentro del mismo día, intercalándolas. 

Para que el horario funcione correctamente es necesario que las tareas ya estén definidas. 

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="fechas-limite">3 - Indicar fechas y horas límites de las tareas 🕐 </h3>  
Para un tarea, se puede indicar una fecha límite de comienzo o finalización, las cuales no deben ser superadas, con el objetivo de asegurar la correcta realización del trabajo dentro de los plazos de tiempo establecidos por los clientes. 

Si una de estas fechas son superadas, la aplicación lanza un aviso a los clientes alarmando del alcance de las fechas establecidas. 

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="duracion-de-las-tareas">4 - Duración de las tareas ⏳ </h3>
Una de las características principales de una tarea es la duración de realización. El usuario puede establecer esta duración y editarla una vez ya introducida. Se puede indicar la duración tanto en minutos, horas o días.  

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="listar-las-tareas">5 - Listar las tareas 📃 </h3>
La lista de tareas es un apartado en el que aparecen todas las tareas con sus nombres y duración de forma simplificada para que tengamos una vista rápida de las tareas que tenemos por delante. 

En esta lista pueden aparecer tanta tareas que hemos realizado como las pendientes de realización.
  
Además podemos organizar según los siguientes filtros:
  - Tareas acabadas
  - Tareas en  curso
  - Tareas por terminar 
  - Fecha de comienzo
  - Fecha de finalización
  - Fecha en la que se añadió 

De esta manera tenemos una lista organizada de todas nuestras tareas. 

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="relacionar-tareas">6 - Relacionar tareas 🔗 </h3> 
Una función importante de la aplicación es la de relacionar tareas, a partir de la cual podemos enlazar tareas que tengan algo en común y que estén relacionadas, de esta forma podemos hacer que empiece una tarea cuando hayamos terminado otra, que dos tareas sirvan de base de una tercera o que una tarea solo pueda empezar cuando ya ha empezado otra paralela al mismo tiempo. 

Muchas son las posibilidades que nos permite la función de relación de tareas.

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="crear-el-calendario">7 - Crear el calendario 📆  </h3>
Del mismo modo que podemos crear un horario, podemos crear también un calendario anual en el que se incluyen todos los meses del año, aunque podemos elegir si queremos ignorar algún mes en específico por alguna razón. 

El calendario está estrechamente relacionado con el horario de las tareas, pues se pueden incluir los horarios que hemos desarrollado en esta función anterior en el calendario, para asi tener toda la información en conjunto.

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="buscador-de-dias">8 - Buscador de días 🔍 </h3>
Dentro del calendario tenemos una función que se llama _Buscador de días_.

Este buscador de días nos permite dirigirnos a un día en concreto del calendario anual.
También podemos buscar un día según ciertas restricciones por ejemplo: 
  - Día en el que comenzó una tarea en específico
  - Día en el que terminó una tarea

---------------------------------------------------------------------------------------------------------------------------------------------------------
<h3 id="priorizar-tareas">9 - Priorizar tareas 📫 </h3>
La última funcionalidad dentro del apartado de las tareas es la de _Priorizar tareas_ con la cual podemos indicar la importancia de las tareas y su relevancia sobre otra. Con esto podemos decirle a la aplicación que llegado a un punto, realice primero las tareas prioritarias y deje para el final las que son menos importantes. 
