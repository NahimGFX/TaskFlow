# taskflow

### **Problema**

Los estudiantes universitarios suelen manejar varias actividades relacionadas con sus estudios, como deberes, pruebas, proyectos y entregas. Al no contar con una herramienta que centralice esta información, pueden olvidar actividades importantes o tener dificultades para organizar su tiempo.

**Usuario objetivo:** Estudiantes de educación superior que buscan una manera sencilla de registrar, organizar y controlar sus actividades académicas.

### **Historias de usuario y criterios de aceptación**

1\. **Visualización de actividades:** Como estudiante, necesito acceder a un listado de mis actividades para identificar rápidamente cuáles debo realizar.\
**Criterio de aceptación:** Cada registro debe mostrar el nombre de la actividad, su prioridad y si se encuentra completada o pendiente.

2\. **Información de las actividades:** Como estudiante, deseo consultar individualmente cada actividad para conocer toda la información relacionada con ella.\
**Criterio de aceptación:** Al seleccionar una actividad, el sistema presenta su título, descripción, prioridad, estado y usuario al que pertenece.

3\. **Registro de actividades:** Como estudiante, quiero incorporar nuevas actividades académicas para llevar un control de mis responsabilidades.\
**Criterio de aceptación:** El sistema permite completar los campos de título, descripción y prioridad. Al registrar la información correctamente, la actividad se muestra en el listado.

4\. **Actualización de actividades:** Como estudiante, necesito modificar los datos de una actividad cuando existan cambios en su información.\
**Criterio de aceptación:** Una vez guardadas las modificaciones, la información actualizada debe visualizarse tanto en el listado como en los detalles de la actividad.

5\. **Eliminación de actividades:** Como estudiante, quiero retirar actividades que ya no forman parte de mis pendientes para mantener organizado mi listado.\
**Criterio de aceptación:** El sistema solicita confirmar la acción y, una vez aceptada, elimina la actividad del listado.

## Alcance de TaskFlow

Problema: necesito organizar plan de estudio y saber cuáles faltan.
Usuario objetivo: estudiante que planifica entregas semanales.

### Historias de usuario y criterios de aceptación

1. Como estudiante de programación, quiero listar mis actividades de estudio para organizar los temas que debo aprender.
   Criterio: la lista muestra el título, la prioridad y el estado de cada actividad de aprendizaje.

2. Como estudiante de programación, quiero consultar el detalle de una actividad para conocer los temas que debo estudiar.
   Criterio: al tocar una tarjeta aparece la descripción completa de la actividad seleccionada.

3. Como estudiante de programación, quiero crear nuevas actividades de estudio para registrar temas que deseo aprender.
   Criterio: el formulario permite registrar una actividad con título, descripción y prioridad, y la lista muestra la nueva tarea.

4. Como estudiante de programación, quiero editar mis actividades de estudio para actualizar los temas o contenidos que debo aprender.
   Criterio: los cambios guardados se reflejan en la lista y en el detalle de la actividad.

5. Como estudiante de programación, quiero eliminar actividades de estudio que ya no necesito para mantener organizada mi planificación.
   Criterio: después de confirmar la eliminación, la actividad desaparece de la lista.

### Modelo de datos

Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas

Lista: tarjetas de tareas y acción para crear.
Detalle: información completa y futuras acciones de editar o eliminar.
Formulario: campos de título, descripción y prioridad.

### Requisitos no funcionales

La navegación debe tener textos comprensibles.
Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API

GET /tasks listar tareas
GET /tasks/:id consultar detalle
POST /tasks crear tarea
PATCH /tasks/:id actualizar tarea
DELETE /tasks/:id eliminar tarea

La API concreta se elegirá después. Estas rutas son requisitos, no
direcciones de un servidor ya conectado.

## Requisitos
Flutter SDK, Android SDK y un emulador o teléfono.

## Instalación
flutter pub get
flutter run

## Arquitectura
View → ViewModel → Repository → TaskApiService → API.

## API y limitaciones
URL, endpoints, campos JSON y qué cambios son simulados.

## Pruebas
flutter analyze
flutter test

## Capturas
![Pantalla principal](screenshots/image1.png)

### Detalle de tarea
![Detalle de tarea](screenshots/image2.png)