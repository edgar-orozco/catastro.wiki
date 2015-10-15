Para integrar una actividad modular a trámites se deben seguir los siguientes pasos:

1. Agregar una entrada a la tabla de **tipoactividades_tramites** 
Donde:

**nombre**: Es el nombre de la acción redactada en infinitivo. (o futuro). Ej. "Solicitar inpección"

**presente**: Es el nombre de la acción redactada en gerundio. ( o presente). Ej. "Se solicita inspección"

**pasado**: Es el nombre de la acción redactada en participio. ( o pasado ). Ej. " Se solicitó inspección"

**callback**: Es la ruta que atiende dicha acción, muestra una forma de captura, mapa, etc.
El callback se invocará siempre con tres parámetros tipo get. Ej. "tramites/solicitudinspeccion"

**getter**: Es la ruta que muestra los datos o una pantalla con nuevas acciones cuando la actividad ha sido guardada, como el callback siempre se invocará con los tres parámetros más el id de la actividad en la que fue gnerada la acción.

**estatus_id**: Es el estado que le va a conferir esta actividad al trámite en general. Es un valor del catalogo **estatus_tramites**, pej. id = 2 quiere decir que esta actividad va a dejar el trámite en estado "En proceso"
Un estatus_id = 3 dejaría al trámite como finalizado.

2. Crear módulo que atiende la acción como cualquier otro módulo funcional.
Sin embargo este módulo siempre recibirá los parámetros tramite_id, tipoactividad_id, departamento_id, 
El módulo deberá ser responsable de almacenar en la tabla de actividades la nueva entrada de actividad, independientemente de sus operaciones normales.
Opcionalmente extender el layout **hooktramite** en las plantillas del módulo, esto para desaparecer encabezado, menú y pié de página que de otra forma se duplicaría. Lo que se desea en esta parte es sólo dejar la funcionalidad correspondiente al nuevo módulo.

3. Una vez guardados los datos necesarios para el módulo deberá regresar a pantalla un pequeño código javascript para indicar que ha finalizado su operación. (En definición todavía)

4. Crear una vista de consulta de sus datos guardados o modificados, unicamente de consulta esta ruta debe ser la que se use en el campo getter
