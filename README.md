# taskflow

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Alcance de TaskFlow

Problema: necesito organizar actividades académicas y saber cuáles faltan.  
Usuario objetivo: estudiante que planifica entregas semanales.

### Historias de usuario y criterios de aceptación
1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   Criterio: la lista muestra título, prioridad y estado de cada tarea.
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   Criterio: al tocar una tarjeta aparece el detalle de la tarea elegida.
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   Criterio: el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   Criterio: los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada para limpiar la lista.
   Criterio: después de confirmar, la tarea desaparece de la lista.

### Modelo de datos
Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas
- **Lista:** tarjetas de tareas y acción para crear.
- **Detalle:** información completa y futuras acciones de editar o eliminar.
- **Formulario:** campos de título, descripción y prioridad.

### Requisitos no funcionales
- La navegación debe tener textos comprensibles.
- Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API que necesitaremos
- GET /tasks        listar tareas
- GET /tasks/:id    consultar detalle
- POST /tasks       crear tarea
- PATCH /tasks/:id  actualizar tarea
- DELETE /tasks/:id eliminar tarea

La API concreta se elegirá después. Estas rutas son requisitos, no
direcciones de un servidor ya conectado.

## TaskFlow
- **Problema:** Necesidad de organizar actividades académicas, realizar seguimiento de entregas pendientes y saber cuáles me faltan por completar.
- **Usuario objetivo:** Estudiante que planifica entregas semanales y gestiona sus tareas académicas cotidianas.

## Requisitos
- Flutter SDK (`^3.13.7` o superior).
- Android SDK (API 21+).
- Emulador Android, teléfono físico o navegador web.

## Instalación
```bash
flutter pub get
flutter run
```

## Arquitectura
- **Flujo de datos:** View → ViewModel → Repository → TaskApiService → API.
- **Nombres de archivos y rutas principales (¿Dónde empezar?):**
  - `lib/main.dart`: Punto de entrada de la app y configuración global de providers.
  - `lib/app/taskflow_app.dart`: Configuración de `MaterialApp` y mapa de rutas con `GoRouter` (`/`, `/new`, `/task/:id`, `/settings`).
  - `lib/core/`: Componentes transversales (`app_theme.dart`, `task_failure.dart`, `user_preferences.dart`, `settings_screen.dart`).
  - `lib/features/tasks/domain/task.dart`: Modelo de datos `Task`.
  - `lib/features/tasks/data/`: Capa de datos (`task_repository.dart`, `remote_task_repository.dart`, `task_api_service.dart`).
  - `lib/features/tasks/presentation/`: Interfaz y ViewModel (`tasks_view_model.dart`, `task_list_screen.dart`, `task_search_controls.dart`, `task_detail_screen.dart`, `task_form_screen.dart`).
  - `test/`: Pruebas unitarias y de widgets (`task_model_test.dart`, `tasks_view_model_test.dart`, `task_widgets_test.dart`, `fake_task_repository.dart`).

## API y limitaciones
- **URL exactas y Endpoints:** `https://jsonplaceholder.typicode.com/todos?userId=2`, `POST /todos`, `PATCH /todos/:id`, `DELETE /todos/:id`.
- **Campos JSON:** `userId`, `id`, `title`, `completed` (con `description` y `priority` asignados por defecto al no ser provistos por la API).
- **Limitación de escrituras:** JSONPlaceholder es un servidor de pruebas de solo lectura. Las operaciones `POST`, `PATCH` y `DELETE` son **simuladas por el servidor remoto** y **no se persisten de forma permanente** al reiniciar la aplicación.

## Pruebas
Comandos de comprobación y calidad de código:
```bash
dart format lib test
flutter analyze
flutter test
```

### Lista de Verificación
- [x] La app inicia y consulta la API
- [x] Lista y detalle muestran la tarea correcta
- [x] Crear, editar y eliminar muestran éxito o error
- [x] Reintentar recupera una carga fallida
- [x] Filtros y preferencias funcionan
- [x] `flutter analyze` y `flutter test` terminan bien

## Capturas
Recomendación de capturas de pantalla para la evidencia:
1. **Lista de tareas:** Pantalla principal con el encabezado del nombre guardado, buscador y tarjetas.
2. **Filtros activos:** Búsqueda por texto, switch de *"Solo pendientes"* activo o mensaje de cero coincidencias.
3. **Detalle de tarea:** Pantalla completa de detalle con botones para editar título y eliminar.
4. **Formulario:** Creación de tarea con validaciones y selector de fecha (`showDatePicker`).
5. **Manejo de errores:** Estado de fallo de conexión mostrando el mensaje de `TaskFailure` y el botón **Reintentar**.

## API de tareas

- **URL exacta de la API:** `https://jsonplaceholder.typicode.com/todos`
- **Parámetro userId configurado:** `userId = 2` (se realizan consultas a `https://jsonplaceholder.typicode.com/todos?userId=2`).
- **Campos recibidos desde la API:** `userId`, `id`, `title`, `completed`.
- **Valores completados por defecto en TaskFlow:**
  - `description`: `"Sin descripción (API)"` (la API remota no provee este campo).
  - `priority`: `"Sin prioridad (API)"` (la API remota no provee este campo).
- **Persistencia de cambios:** Marcar o desmarcar una tarea como completada actualiza únicamente la copia en memoria local (`RemoteTaskRepository`). La API de prueba JSONPlaceholder no persiste cambios permanentes en el servidor remoto, por lo que al reiniciar la aplicación se volverán a cargar los datos originales del servidor.

## Estados de la interfaz

TaskFlow maneja cuatro estados asíncronos en la pantalla principal (`TaskListScreen`):

1. **Estado de Carga (`isLoading = true`)**:
   - **UI**: Muestra un indicador giratorio `CircularProgressIndicator` en el centro de la pantalla.
   - **Disparador**: Se activa cuando `loadTasks()` inicia la consulta asíncrona a la API.

2. **Estado de Éxito (Lista con datos)**:
   - **UI**: Renderiza la lista de tareas con `ListView.builder` y habilita el gesto de deslizar hacia abajo (`RefreshIndicator`) y el botón de recarga en el `AppBar`.
   - **Disparador**: Se activa cuando la respuesta HTTP devuelve datos correctamente (`statusCode == 200`).

3. **Estado de Error (`errorMessage != null`)**:
   - **UI**: Muestra el mensaje *"No se pudieron cargar las tareas."* centrado en pantalla junto a un botón **"Reintentar"**.
   - **Cómo provocarlo**: Desactivando la conexión a internet en el dispositivo/emulador o ingresando una URL o endpoint incorrecto en Dio.
   - **Recuperación**: Al presionar **"Reintentar"**, se invoca `context.read<TasksViewModel>().loadTasks()`. Una vez restablecida la conexión, la app recupera la lista de tareas de forma dinámica **sin necesidad de reiniciar la aplicación**.

4. **Estado Vacío (`isEmpty = true`)**:
   - **UI**: Muestra el mensaje *"Todavía no hay tareas para mostrar."* centrado junto a un botón **"Actualizar"**.
   - **Cómo provocarlo**: Consultando un `userId` que no tenga tareas asignadas o configurando una lista vacía `[]` en el repositorio.
   - **Recuperación**: Presionar el botón **"Actualizar"** vuelve a consultar la fuente de datos.

## Formulario de Tareas y Selección de Fecha

Se ha implementado la pantalla `TaskFormScreen` accesible mediante el botón flotante `+ Nueva tarea` (`/new`):

- **Modelo de borrador (`TaskDraft`)**: Almacena de forma temporal los datos ingresados: `title`, `description`, `priority` y `dueDate` (opcional).
- **Validaciones personalizadas**:
  - `title`: Requerido. Muestra *"Por favor, ingresa un título para la tarea."* si está vacío, o *"El título debe tener al menos 3 caracteres."* si tiene menos de 3 letras.
- **Selector de fecha (`showDatePicker`)**: Permite seleccionar una fecha límite opcional mediante un calendario nativo. Si no se selecciona ninguna fecha, el borrador mantiene `dueDate = null` y se guarda con la etiqueta `"Sin fecha límite"`.
- **Retorno de datos**: Al presionar **"Guardar borrador"**, se ejecuta `context.pop(draft)` devolviendo el borrador a `TaskListScreen`, la cual muestra una notificación flotante (`SnackBar`) con el título y la fecha límite seleccionada.

## Operaciones CRUD y Simulación de Escrituras en JSONPlaceholder

Se implementó el ciclo de vida completo de operaciones CRUD (`POST`, `PATCH`, `DELETE`) en TaskFlow comunicándose con la API remota a través de Dio:

1. **Creación de Tarea (`POST /todos`)**:
   - En la vista principal, al presionar `+ Nueva tarea` y enviar el borrador válido, se ejecuta `createTask(title, description, priority)`.
   - Dio envía una solicitud `POST` a `/todos`.
   - **Respuesta**: El servidor responde con `HTTP 201 Created` y un objeto JSON con un nuevo ID simulado (`id: 201`).
   - **UI**: Muestra un `SnackBar` con el mensaje *"Tarea creada"* y la añade a la lista local del `TasksViewModel`.

2. **Edición de Tarea (`PATCH /todos/:id`)**:
   - En la vista de detalle `TaskDetailScreen`, al presionar el botón **Editar título**, un diálogo `AlertDialog` permite ingresar un nuevo título.
   - Dio envía una solicitud `PATCH` a `/todos/:id` con el título modificado.
   - **Respuesta**: El servidor responde con `HTTP 200 OK`.
   - **UI**: Muestra un `SnackBar` con el mensaje *"Tarea actualizada"* y refresca la vista de detalle y la lista.

3. **Eliminación de Tarea (`DELETE /todos/:id`)**:
   - En la vista de detalle, al presionar **Eliminar tarea**, un diálogo de confirmación `AlertDialog` pregunta *"¿Eliminar [título]?"*.
   - Si el usuario confirma, Dio envía una solicitud `DELETE` a `/todos/:id`.
   - **Respuesta**: El servidor responde con `HTTP 200 OK`.
   - **UI**: Remueve la tarea de la lista en `TasksViewModel` y regresa a la pantalla principal con `context.pop()`.

> [!NOTE]
> **Anotación sobre JSONPlaceholder**: JSONPlaceholder es una API pública de prueba de solo lectura. Las operaciones de escritura (`POST`, `PATCH`, `DELETE`) son **simuladas por el servidor remoto**. Esto significa que aunque el servidor responde con códigos HTTP exitosos (200 OK / 201 Created), **los cambios no se persisten de forma permanente en la base de datos remota de JSONPlaceholder**. Si la aplicación se reinicia o se fuerza una recarga completa (`loadTasks`), los datos originales del usuario en la API volverán a mostrarse.

## Manejo de Excepciones de Dominio y Control de Envíos

Se agregaron mecanismos robustos para la gestión de errores y prevención de solicitudes duplicadas:

1. **Excepción de Dominio (`TaskFailure`)**:
   - `lib/core/task_failure.dart` define una excepción limpia sin exponer errores técnicos de la red al usuario.
   - `RemoteTaskRepository` captura `DioException` y distingue:
     - **Error de Red/Conexión**: *"Revisa tu conexión a internet."*
     - **Timeout del servidor**: *"El servidor tardó demasiado."*
     - **Respuesta de estado HTTP (4xx/5xx)**: *"La API respondió con HTTP [código]."*
     - **Fallo de formato de datos**: *"La API devolvió datos inesperados."*

2. **Protección contra Envíos Repetidos (`isSaving`)**:
   - `TasksViewModel` gestiona la variable de estado `isSaving`.
   - En las operaciones `createTask`, `updateTask` y `deleteTask`, si `isSaving == true`, se ignora cualquier llamada subsecuente hasta que termine la petición.
   - Garantiza que el usuario no envíe duplicados ni ejecute solicitudes paralelas por pulsar el botón múltiples veces.

3. **Reintento de Carga**:
   - Al detectarse un fallo de red o error de API, la UI muestra el mensaje limpio contenido en `TaskFailure` junto con el botón **Reintentar**.
   - Al pulsar **Reintentar**, se ejecuta `loadTasks()`, restableciendo la lista una vez resuelto el problema de conexión sin necesidad de reiniciar la app.

## Pruebas Automatizadas (Unitarias y Widgets)

Se configuró el conjunto de pruebas unitarias y de widgets en el directorio `test/`:

1. **Prueba de Modelo (`test/task_model_test.dart`)**:
   - Comprueba la conversión de JSON de la API (`completed` -> `isCompleted`) y la asignación de valores por defecto para campos ausentes (`priority`, `description`).

2. **Fake de Repositorio (`test/fake_task_repository.dart`)**:
   - Implementa `TaskRepository` con la firma de 3 parámetros en `createTask(title, description, priority)`. Permite simular éxito y fallos controlados (`shouldFail = true`) para testing.

3. **Pruebas de ViewModel (`test/tasks_view_model_test.dart`)**:
   - Prueba el estado de lista vacía (`isEmpty == true`) al cargar 0 tareas.
   - Prueba la captura de errores en `loadTasks()` cuando el repositorio lanza una excepción, verificando que `errorMessage` contenga datos y `tasks` quede vacía.

4. **Pruebas de Widgets (`test/task_widgets_test.dart`)**:
   - Prueba que el formulario `TaskFormScreen` solicite un título al presionar **Guardar** con el campo vacío (*"Escribe un título."*).
   - Prueba la UI de `TaskListScreen` con estado vacío usando `FakeTaskRepository([])`.

## Persistencia de Configuración del Usuario (SharedPreferencesAsync)

Se ha integrado el paquete `shared_preferences` para almacenar y consultar preferencias locales del usuario de forma asíncrona:

1. **Servicio de Preferencias (`lib/core/user_preferences.dart`)**:
   - Utiliza `SharedPreferencesAsync` para gestionar la clave `'user_name'`.
   - `readName()`: Lee el nombre almacenado localmente de forma asíncrona (retornando `'Estudiante'` como valor inicial si no existe).
   - `saveName(name)`: Guarda el nombre procesado en el almacenamiento local del dispositivo.

2. **Pantalla de Configuración (`lib/core/settings_screen.dart`)**:
   - Accesible mediante la ruta `/settings` y el ícono de engranaje (⚙️) en las acciones del `AppBar`.
   - Muestra un campo `TextField` que carga el nombre actual y permite guardarlo asíncronamente con retroalimentación vía `SnackBar`.

3. **Persistencia entre Reinicios**:
   - El nombre guardado se refresca dinámicamente en el encabezado principal (`Mis tareas - [TuNombre]`).
   - Los datos persisten de manera local en el sistema de archivos del dispositivo, manteniéndose guardados incluso después de detener y reiniciar la aplicación.

## Búsqueda, Filtros y Accesibilidad (Semantics y Tooltips)

Se han integrado controles de búsqueda, filtros dinámicos y características de accesibilidad en la pantalla principal:

1. **Estado de Búsqueda y Lista Derivada (`TasksViewModel`)**:
   - Variables de estado `query` (búsqueda por texto) y `onlyPending` (filtro booleano de tareas pendientes).
   - Getter `visibleTasks`: Calcula dinámicamente la lista de tareas visibles a partir de la lista original sin modificarla ni realizar peticiones innecesarias a la API.
   - Métodos `setQuery()`, `setOnlyPending()` y `clearFilters()`, que notifican a los observadores mediante `notifyListeners()`.

2. **Controles de Búsqueda que Preservan el Foco (`TaskSearchControls`)**:
   - Implementado como un `StatefulWidget` en `lib/features/tasks/presentation/task_search_controls.dart`.
   - Utiliza un `TextEditingController` local para evitar que el cursor o el foco del teclado se pierdan durante las reconstrucciones de la interfaz.
   - Incluye un `TextField` para buscar por título, un `SwitchListTile` para *"Solo pendientes"* y el botón *"Limpiar filtros"* para restablecer el estado.

3. **Manejo de Cero Coincidencias**:
   - En `TaskListScreen`, se diferencia la lista sin tareas devueltas por la API del resultado de aplicar filtros.
   - Si `visibleTasks` no contiene elementos debido a los filtros activos, la UI muestra el mensaje centrado: *"No hay resultados para estos filtros."*.

4. **Accesibilidad y Guías de Diseño**:
   - **Tooltips**: Los botones de acción representados únicamente por íconos en la barra superior incorporan etiquetas legibles para lectores de pantalla (`tooltip: 'Actualizar tareas'`, `tooltip: 'Configuración'`).
   - **Diferenciación multimodal**: Los estados de las tareas no dependen únicamente del color, integrando íconos representativos (`Icons.check_circle` frente a `Icons.radio_button_unchecked`) combinados con descripciones textuales.