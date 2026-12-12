# Presentación escrita de TaskFlow

## 1. Proyecto
- **Repositorio:** https://github.com/JossyFQ/TaskFlow
- **APK:** [TaskFlow](https://drive.google.com/file/d/1po8GcQSKtFWTKgmCrQAKdhQD4bKd8Web/view)
- **Problema que resuelve:** Resuelve la desorganización en la gestión de tareas cotidianas al permitir registrar, visualizar, filtrar y actualizar actividades de forma sencilla. Facilita el seguimiento del estado de cada pendiente conectándose a un servicio remoto.
- **Usuario objetivo:** Personas y estudiantes o profesionales que requieran organizar y gestionar sus actividades y proyectos personales desde un dispositivo móvil Android.
- **Historial:** El repositorio muestra al menos 16 commits del curso (actualmente cuenta con 21 commits registrados).

## 2. Resultado de la aplicación
! [Listado remoto de tareas](capturas/01-lista.png)  
Muestra la lista principal de tareas obtenida desde la API remota con el título, prioridad y estado de cada una.

! [Detalle de una tarea](capturas/02-detalle.png)  
Muestra la vista en detalle con la información completa de la tarea seleccionada.

! [Formulario y validación](capturas/03-formulario.png)  
Muestra el formulario para crear o editar tareas con la validación de campos obligatorios.

! [Error recuperable y Reintentar](capturas/04-error.png)  
Muestra el mensaje de error de conexión y el botón de "Reintentar" para recuperar la información.

## 3. Cómo funciona
- **Arquitectura:** View → ViewModel → Repository → TaskApiService → API.
- **API y endpoint utilizado:** `https://jsonplaceholder.typicode.com/todos` utilizando los métodos HTTP `GET` (consultar tareas), `POST` (crear tarea), `PUT`/`PATCH` (actualizar tarea) y `DELETE` (eliminar tarea).
- **Flujo comprobado:** Listar tareas remotas, ver el detalle de una tarea seleccionada y crear/actualizar una tarea desde el formulario.
- **Pruebas:** `flutter analyze` finalizado con *No issues found!* y `flutter test` con *All tests passed!* (100% de pruebas pasadas exitosamente).
- **Limitación conocida:** La API de prueba (JSONPlaceholder) es un servicio de simulacro (mock). Las llamadas `POST`, `PUT` y `DELETE` retornan códigos de respuesta exitosos, pero no persisten los datos de forma permanente en el servidor remoto.
