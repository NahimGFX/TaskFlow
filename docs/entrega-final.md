# Presentación escrita de TaskFlow

## 1. Proyecto
- Repositorio: https://github.com/NahimGFX/TaskFlow
- APK: archivo de Android `TaskFlow.apk`, entregado por separado junto con esta presentación.
- Problema que resuelve: Los estudiantes universitarios suelen llevar por separado el registro de sus deberes, proyectos y entregas, lo que dificulta saber qué les falta por hacer. TaskFlow reúne estas actividades en una lista y permite buscar por título y filtrar las tareas pendientes.
- Usuario objetivo: Estudiantes de educación superior que necesitan organizar sus actividades académicas y seguir su avance.
- Historial: el repositorio muestra al menos 16 commits del curso.

## 2. Resultado de la aplicación

![Listado remoto de tareas](capturas/01-lista.png)

Al abrir «Mis tareas», la aplicación carga las tareas de JSONPlaceholder y distingue con iconos las pendientes de las completadas.

![Detalle de una tarea](capturas/02-detalle.png)

Al seleccionar una tarea pendiente, se abre su detalle con el título, el estado, los valores que usa la app cuando la API no incluye descripción ni prioridad y el identificador del usuario de prueba.

![Formulario y validación](capturas/03-formulario.png)

Al pulsar «Guardar» con el título vacío en la prueba de interfaz, el formulario permanece abierto y muestra «Escribe un título.».

![Error recuperable y Reintentar](capturas/04-error.png)

Al simular un fallo de conexión en la prueba de interfaz, la lista muestra «Revisa tu conexión a internet.» y ofrece «Reintentar», que recuperó el listado en el siguiente intento.

## 3. Cómo funciona
- Arquitectura: View → ViewModel → Repository → TaskApiService → API.
- API y endpoint utilizado: JSONPlaceholder, con base `https://jsonplaceholder.typicode.com`. Se usa `GET /todos?userId=2` para listar, `POST /todos` para crear, `PATCH /todos/{id}` para guardar la edición y `DELETE /todos/{id}` para eliminar. La vista de detalle usa la tarea cargada en la lista.
- Flujo comprobado: se verificaron el listado remoto y el detalle; en una prueba de interfaz con datos de ejemplo, se marcó una tarea como completada y se comprobó el cambio de estado en el detalle. También se verificaron la validación del título y la recuperación del listado tras reintentar.
- Pruebas: `flutter analyze` reportó 7 observaciones de nivel informativo, incluida una sobre el uso de `BuildContext` después de una operación asíncrona. `flutter test` ejecutó las 4 pruebas del repositorio y todas pasaron. La prueba adicional de interfaz para las evidencias también pasó.
- Limitación conocida: JSONPlaceholder simula las escrituras. Los cambios se reflejan en memoria y una nueva consulta a la API vuelve a cargar los datos de ejemplo.
