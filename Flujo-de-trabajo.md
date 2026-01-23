# Flujo de trabajo Fase 1 

| Nombre| Ubicación (url/directorio)| Propósito
| :--- | :--- | :--- |
|Proyecto Z| https://github.com/Jhonatan1217/proyecto-0-|Gestionar cambios y avances del proyecto|
|Repositorio Local|/ruta/al/repositorio/decadamiembro/ProyectoZ|Gestionar cambios y avances del proyecto|

| Nombre de la rama | Propósito |
| :--- | :--- | 
|main|Almacenar la versión mas reciente y funcional del código y llevar el historial de los cambios|
|Respaldo|Tener una copia de seguridad aparte de la rama main y rama de prueba de integración|


# Flujo de trabajo Fase 2

| Nombre| Ubicación (url/directorio)| Propósito
| :--- | :--- | :--- |
|Proyecto Z| https://github.com/Jhonatan1217/proyecto-0-|Gestionar cambios y avances del proyecto|
|Repositorio Local|/ruta/al/repositorio/decadamiembro/ProyectoZ|Gestionar cambios y avances del proyecto|

| Nombre de la rama | Propósito |
| :--- | :--- | 
|main|La rama main contiene el código estable del sistema y representa las versiones oficiales del proyecto. En esta rama únicamente se integran versiones previamente validadas desde la rama release. Su propósito es mantener un historial confiable de entregas listas para uso o despliegue.|
|develop|La rama develop concentra el desarrollo activo del proyecto y actúa como punto de integración de las funcionalidades implementadas en las ramas feature. Desde esta rama se crean nuevas ramas de desarrollo y ramas release. Su propósito es mantener una versión del sistema en constante evolución, aún no destinada a producción.|
|release|La rama release se utiliza para preparar una versión del sistema lista para entrega o despliegue. Se crea a partir de la rama develop cuando todas las funcionalidades planificadas han sido integradas. En esta rama únicamente se realizan correcciones menores, ajustes finales y actualizaciones de documentación. Una vez validada, la rama release se fusiona con main para generar la versión oficial y se integra nuevamente en develop para mantener la consistencia del código.|
|feature/|Las ramas feature se utilizan para el desarrollo de nuevas funcionalidades del sistema. Cada rama feature se crea a partir de la rama develop y está asociada a una tarea o historia de usuario específica. Su propósito es permitir el desarrollo aislado de funcionalidades sin afectar la estabilidad del código principal. Una vez la funcionalidad es completada y validada, la rama feature se integra nuevamente en develop y posteriormente es eliminada.|