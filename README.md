# TaskFlow

TaskFlow es una aplicación Flutter para estudiantes universitarios que necesitan organizar deberes, proyectos y entregas. Reúne sus actividades en una lista y permite consultar cuáles siguen pendientes.

## Funciones

| Acción | Qué hace la aplicación |
| --- | --- |
| Consultar tareas | Muestra el título, la prioridad y el estado. Permite buscar por título y filtrar por tareas pendientes. |
| Ver el detalle | Muestra el título, la descripción, la prioridad, el estado y el identificador del usuario de prueba. |
| Crear una tarea | Solicita título, descripción y prioridad. El título debe tener al menos tres caracteres. |
| Actualizar una tarea | Permite editar el título y marcar la tarea como completada o pendiente. |
| Eliminar una tarea | Solicita confirmación antes de retirarla del listado. |

Si falla la carga, la aplicación muestra un mensaje y permite reintentar. Si se abre un identificador inexistente, muestra que la tarea no se encontró.

## Ejecutar en Android

Se necesita Flutter con Dart compatible con `^3.13.7`, Android SDK y un emulador o un dispositivo Android. La lista remota requiere conexión a internet.

Desde la raíz del proyecto, ejecuta estos comandos.

```bash
flutter pub get
flutter run
```

Para generar el APK de entrega, ejecuta `flutter build apk --release`. El archivo se genera en `build/app/outputs/flutter-apk/app-release.apk`.

## Arquitectura y datos

La interfaz usa Provider para observar el `TasksViewModel`. El modelo de vista consulta `TaskRepository`, cuya implementación remota llama a `TaskApiService` mediante Dio.

El modelo `Task` contiene `id`, `title`, `description`, `priority`, `isCompleted` y `userId`. El servicio consulta `https://jsonplaceholder.typicode.com` con estos métodos.

| Método y ruta | Uso |
| --- | --- |
| `GET /todos?userId=2` | Cargar el listado del usuario de prueba. El detalle usa la tarea que ya se cargó. |
| `POST /todos` | Simular la creación de una tarea. |
| `PATCH /todos/{id}` | Simular la edición del título. |
| `DELETE /todos/{id}` | Simular la eliminación. |

JSONPlaceholder simula las escrituras. La app guarda los cambios en memoria durante la sesión y al actualizar vuelve a cargar los datos de ejemplo. Como la API no proporciona descripción ni prioridad en las tareas de ejemplo, la interfaz muestra «Sin descripción (API)» y «Sin prioridad (API)».

## Pruebas

```bash
flutter analyze
flutter test
```

La verificación de la entrega registró 4 pruebas aprobadas y 7 observaciones informativas del analizador.

## Capturas y presentación

### Listado remoto

![Listado remoto de tareas con sus estados](docs/capturas/01-lista.png)

### Detalle de una tarea

![Detalle y acciones de una tarea](docs/capturas/02-detalle.png)

La [presentación escrita](docs/entrega-final.md) incluye también las capturas de validación del formulario y recuperación tras un error de conexión.
