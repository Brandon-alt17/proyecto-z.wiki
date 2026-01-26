| No. de <br>requerimiento| Nombre requerimiento| Descripción funcional de requerimiento |
| :--- | :--- | :--- |
| RF-1| El sistema tendrá una landing page |En la landing page se podrá elegir a donde quiere ir el usuario entre las opciones (horario, instructor, zonas, áreas, trimestre, y crear horario)|
| RF-2| El usuario podrá visualizar el horario de cada zona | La información que el usuario visualizará será la siguiente: <br><br>-Número ficha <br>-Nivel de ficha <br>-Trimestre <br>-Instructor <br>-Tipo instructor <br>-Competencia|
| RF-3| El sistema permite al usuario agregar información a un espacio libre del horario|
| RF-4| El sistema permite al usuario actualizar la información que aparece en un campo ocupado del horario|
| RF-5| El sistema permite al usuario inhabilitar un registro de horario de una zona
| RF-6| El sistema pedirá una confirmación para limpiar la información del horario|
| RF-7| El sistema permite al usuario exportar en PDF el horario de una zona.|
| RF-8| El sistema permite al usuario visualizar las zonas existentes|
| RF-9| El sistema permite al usuario agregar zonas|
| RF-10| El sistema permite al usuario actualizar las zonas|
| RF-11| El sistema permite al usuario cambiar el estado de las zonas|
| RF-12| El usuario podrá visualizar los instructores existentes|
| RF-13| El sistema permite al usuario agregar instructores|
| RF-14| El sistema permite al usuario actualizar la información de los instructores|
| RF-15| El sistema permite al usuario cambiar el estado de los instructores|
| RF-16| El usuario podrá visualizar las áreas existentes|
| RF-17| El sistema permite al usuario agregar un área|
| RF-18| El sistema permite al usuario actualizar la información de área|
| RF-19| El sistema permite al usuario cambiar el estado de las áreas|
| RF-20| El usuario podrá visualizar los trimestres existentes|
| RF-21| El sistema permite al usuario agregar un trimestre|
| RF-22| El sistema permite al usuario actualizar la información del trimestre|
| RF-23| El sistema permite al usuario cambiar el estado de trimestre|

**Requisitos agregados para la Fase 2 del proyecto**
| No. de <br>requerimiento| Nombre requerimiento| Descripción funcional de requerimiento |
| :--- | :--- | :--- |
| RF-24| El sistema permitirá visualizar la cantidad de horas por bloque de clase| El sistema calculará automáticamente las horas (TIME) del bloque de clases según los seleccionados y se mostrarán en el horario.|
| RF-25| El sistema sumará automáticamente dos horas de trabajo autónomo en las horas por bloque.|
| RF-26| El horario incluirá la información de la actividad del proyecto|
| RF-27| El horario contará con la información de la temática impartida en esa disponibilidad|
| RF-28| El sistema permitirá exportar en PDF el reporte resumido del horario mediante un botón de descarga disponible en la vista Horarios .|
| RF-29| El sistema validará si un instructor tiene un bloque ocupado en otro horario antes de permitir la creación de la trimestralización.|
| RF-30| El rol coordinador podrá devolver el horario justificando el por qué en el módulo solicitudes.|
| RF-31| El sistema tendrá un módulo llamado solicitudes en el cual se podrán ver los horarios devueltos, aprobados y pendientes, visibles para rol de coordinador e instructor.|
| RF-32| El sistema permitirá registrar el tiempo de duración del trimestre.|
| RF-33| El estado inicial de cada horario será pendiente.|
| RF-34| El estado de los horarios se actualizará automáticamente al ser devuelto, enviado por primera vez o aprobado|
| RF-35| El sistema no permitirá la edición de los horarios en estado pendiente o aprobado.|
| RF-36| En el sistema se modificará el formulario “Crear trimestralización” en la vista Horarios.|
| RF-37| El sistema permitirá reenviar los horarios devueltos.|
| RF-38| El sistema enviará un aviso inmediato por correo electrónico al instructor informando la validación de su horario. |
| RF-39| El sistema permitirá redireccionar al módulo de horarios editable desde el módulo de solicitudes.|
| RF-40| El rol coordinador podrá aprobar los horarios.|
| RF-41| El rol coordinador tendrá acceso completo a todos los módulos de la aplicación.|
| RF-42| El rol instructor podrá crear horarios.|
| RF-43| El rol visualizador solo podrá visualizar el módulo horarios con restricciones.|
| RF-44| El rol visualizador podrá ingresar al sistema sin iniciar sesión.|
| RF-45| El rol administrador podrá crear cuentas de rol instructor.|
| RF-46| El rol instructor podrá enviar la trimestralización al rol coordinador.|
| RF-47| El rol instructor sólo podrá crear una trimestralización dependiendo de su área asignada.|
| RF-48| El rol instructor podrá iniciar sesión. |
| RF-49| El rol coordinador podrá cambiar y recuperar contraseña.|
| RF-50| La contraseña deberá tener caracteres especiales para su seguridad.|
| RF-51| La contraseña será el documento de identidad al ser una cuenta nueva hasta que se haga el cambio de contraseña.|
| RF-52| El sistema permitirá habilitar o inhabilitar la visualización de la contraseña  al momento del login.|
| RF-53| El rol coordinador puede iniciar sesión.|
| RF-54| El rol administrador podrá crear los usuarios coordinadores.|
| RF-55| En el sistema solo se podrá tener un administrador registrado.|
| RF-56| Se reestructurará el nombre de los campos que hagan mención a “ficha” y se cambiará a grupo de aprendices.|
| RF-57| El  rol instructor podrá asociar un líder de grupo a cada grupo de aprendices.|
| RF-58| El sistema tendrá el módulo de grupos en el cuál se podrá administrar y visualizar los datos de los grupos.|
| RF-59| El sistema tendrá el módulo grupos a la cual podrán acceder los roles: Instructores, Coordinador.|
| RF-60| El sistema permitirá registrar grupos a través de un formulario en la vista Grupos.|
| RF-61| El sistema no permitirá registrar más de un grupo con el mismo número de grupo.|
| RF-62| El sistema rellenará los campos de los datos de los grupos en el formulario “Crear trimestralización” usando el número de grupo.|
| RF-63| El sistema verificará que el programa de formación del grupo corresponda con el nivel.|
| RF-64| Comprobar los componentes curriculares de los programas.|
| RF-65| Se reestructurará el nombre del campo “descripción” y ahora se llamará justificación.|
| RF-66| El sistema permitirá seleccionar la modalidad de formación ( Presencial, Virtual, A distancia).|
| RF-67| El sistema permitirá seleccionar los niveles de formación:  técnico, tecnólogo, auxiliar y operario.|
| RF-68| El sistema mostrará los programas de formación dependiendo del nivel del grupo.|
| RF-69| El sistema mostrará un badge de notificación en el ícono del módulo solicitudes cuando existan elementos pendientes de revisión.|
| RF-70| El rol instructor podrá cambiar y recuperar contraseña.|
| RF-71| El sistema monitoreará la carga horaria de los instructores para no sobrepasar sus límites de hora según su tipo de contrato.|
| RF-72| El sistema monitoreará las actividades extracurriculares de los instructores para que con estas no excedan su carga horaria.|
| RF-73| El sistema deberá de filtrar las zonas por el área.|
| RF-74| Los roles coordinador, administrador e instructor podrán cerrar sesión cuando lo deseen.|
| RF-75| Para todos los roles la sesión se cerrará automáticamente después de 30 minutos de inactividad.|
| RF-76| El sistema permitirá filtrar el módulo de historial por: Zona, Área, Trimestre, Fecha.|
| RF-77| El sistema permitirá a los roles Coordinador e Instructor ver y editar sus datos desde el módulo perfil.|
| RF-78| El sistema contará con una landing page que permite al usuario iniciar sesión o acceder como visitante.|
| RF-79| El sistema validará, al momento de registrar un instructor, que no exista previamente uno con la misma información, con el fin de evitar registros duplicados.|
