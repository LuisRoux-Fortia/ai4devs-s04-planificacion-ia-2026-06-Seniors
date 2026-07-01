# User Stories del MVP

## Resumen del producto

* **Producto:** FlowSync — aplicación web de gestión de tareas personales que mantiene las tareas del usuario sincronizadas con su Google Calendar.
* **Usuarios principales:** Profesional del conocimiento (knowledge worker) de 25 a 45 años, uso individual, que ya usa Google Calendar a diario y gestiona sus pendientes en una herramienta separada.
* **Problema que resuelve:** Elimina la doble gestión manual entre la lista de tareas y el calendario: las tareas con fecha aparecen automáticamente como eventos y los cambios fluyen entre ambos, evitando el trabajo manual de copiar y mantener alineadas ambas herramientas.
* **Alcance del MVP:** Registro y autenticación de usuarios; CRUD completo de tareas con estados; filtrado y organización básica; exportación a CSV; y sincronización con Google Calendar (con dirección primaria FlowSync → Google Calendar). Es estrictamente individual; quedan fuera equipos/tareas compartidas, otros calendarios (Outlook/iCal), notificaciones push/email, app móvil nativa, etiquetas/proyectos/subtareas y recordatorios configurables más allá de los de Google Calendar.

---

## Épica / Módulo: Autenticación y gestión de cuenta

### Story 1

**User story:**
Como visitante, quiero crear una cuenta con mi email y contraseña, para poder acceder a FlowSync y gestionar mis tareas de forma privada.

**Criterios de aceptación:**

1. Given que estoy en la pantalla de registro, When ingreso un email con formato válido y una contraseña de al menos 8 caracteres y confirmo, Then el sistema crea mi cuenta y me autentica.
2. Given que ingreso una contraseña de menos de 8 caracteres, When intento registrarme, Then el sistema rechaza el registro y muestra un mensaje de validación comprensible indicando el requisito de longitud.
3. Given que el email ya está registrado, When intento crear una cuenta con ese email, Then el sistema me indica que el email ya existe y me ofrece ir al inicio de sesión.
4. Given que ingreso un email con formato inválido, When intento registrarme, Then el sistema muestra un error de validación claro y no crea la cuenta.

### Story 2

**User story:**
Como usuario recién registrado, quiero llegar a una pantalla de bienvenida (onboarding mínimo), para entender en una frase qué hace FlowSync y ser invitado a crear mi primera tarea.

**Criterios de aceptación:**

1. Given que completé el registro exitosamente, When accedo por primera vez, Then el sistema muestra una pantalla de bienvenida con una frase que explica qué hace FlowSync.
2. Given que estoy en la pantalla de bienvenida, When la visualizo, Then incluye una invitación o acción visible para crear mi primera tarea.
3. Given que uso la acción de crear la primera tarea desde la bienvenida, When la selecciono, Then el sistema me lleva al flujo de creación de tarea.

### Story 3

**User story:**
Como usuario registrado, quiero iniciar y cerrar sesión con mi email y contraseña, para acceder a mis tareas de forma segura y terminar mi sesión cuando lo necesite.

**Criterios de aceptación:**

1. Given que tengo una cuenta, When ingreso mi email y contraseña correctos, Then el sistema me autentica y mantiene la sesión mediante token de acceso.
2. Given que ingreso credenciales incorrectas, When intento iniciar sesión, Then el sistema rechaza el acceso y muestra un mensaje de error comprensible.
3. Given que estoy autenticado, When elijo cerrar sesión, Then el sistema invalida mi sesión y me redirige a la pantalla de inicio de sesión.
4. Given que otro usuario está autenticado, When accede a la aplicación, Then nunca puede ver las tareas ni datos de otro usuario. (asumido: aislamiento verificado a nivel de listado/consulta de tareas)

---

## Épica / Módulo: Gestión de tareas (CRUD)

### Story 4

**User story:**
Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar mis pendientes de forma rápida.

**Criterios de aceptación:**

1. Given que estoy autenticado, When creo una tarea con un título válido (con descripción y fecha límite opcionales), Then el sistema guarda la tarea y la asocia a mi cuenta.
2. Given que intento crear una tarea sin título, When confirmo la creación, Then el sistema rechaza la operación y muestra un mensaje indicando que el título es obligatorio.
3. Given que creo una tarea nueva, When se guarda, Then su estado inicial es `pending`.
4. Given que creo una tarea sin descripción ni fecha límite, When la guardo, Then el sistema la acepta como válida (ambos campos son opcionales).

### Story 5

**User story:**
Como usuario autenticado, quiero ver el listado de mis tareas, para saber qué pendientes tengo.

**Criterios de aceptación:**

1. Given que tengo tareas creadas, When abro el listado, Then veo mis tareas con al menos su título, estado y fecha límite (si la tienen).
2. Given que tengo tareas, When se muestra el listado por defecto, Then aparece ordenado de forma que las más relevantes para "hoy" son visibles primero. (asumido: el criterio exacto de ordenación se define en refinamiento según el PRD)
3. Given que no tengo ninguna tarea (cuenta nueva o todas archivadas), When abro el listado, Then veo un estado vacío con una invitación a crear la primera tarea.
4. Given que tengo hasta 200 tareas, When abro el listado, Then carga en menos de 1 segundo.

### Story 6

**User story:**
Como usuario autenticado, quiero editar cualquier campo de una tarea existente, para mantener mis pendientes actualizados.

**Criterios de aceptación:**

1. Given que tengo una tarea existente, When edito su título, descripción o fecha límite y guardo, Then el sistema persiste los cambios.
2. Given que edito el título dejándolo vacío, When intento guardar, Then el sistema rechaza el cambio y muestra un mensaje de validación.
3. Given que edito una tarea, When guardo los cambios, Then el listado refleja los valores actualizados.

### Story 7

**User story:**
Como usuario autenticado, quiero cambiar el estado de una tarea entre `pending`, `completed` y `archived`, para reflejar su avance real.

**Criterios de aceptación:**

1. Given que tengo una tarea en estado `pending`, When la marco como `completed`, Then el sistema actualiza su estado a `completed`.
2. Given que tengo una tarea, When la archivo, Then su estado cambia a `archived` y deja de aparecer en la vista de tareas activas. (asumido)
3. Given una tarea completada o archivada, When la reactivo, Then el sistema permite volverla a `pending`. (asumido)

### Story 8

**User story:**
Como usuario autenticado, quiero borrar una tarea, para eliminar pendientes que ya no me sirven.

**Criterios de aceptación:**

1. Given que tengo una tarea, When elijo borrarla y confirmo, Then el sistema la elimina y deja de aparecer en mi listado.
2. Given que borro una tarea, When se completa la operación, Then la tarea no puede recuperarse desde el listado. (asumido: no hay papelera en el MVP)
3. Given que otra sesión mía consulta el listado, When la tarea fue borrada, Then ya no se muestra.

---

## Épica / Módulo: Organización y filtrado

### Story 9

**User story:**
Como usuario autenticado, quiero filtrar mis tareas por estado, para enfocarme solo en las que me interesan en un momento dado.

**Criterios de aceptación:**

1. Given que tengo tareas en distintos estados, When aplico el filtro "pendientes", Then el listado muestra únicamente tareas en estado `pending`.
2. Given que aplico el filtro "completadas", When lo selecciono, Then el listado muestra únicamente tareas en estado `completed`.
3. Given que un filtro no arroja resultados, When lo aplico, Then el sistema muestra un estado vacío coherente con el filtro seleccionado. (asumido)
4. Given que tengo un filtro aplicado, When lo quito, Then vuelvo a ver el conjunto de tareas correspondiente por defecto.

---

## Épica / Módulo: Exportación

### Story 10

**User story:**
Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para poder llevarme mis datos fuera de FlowSync.

**Criterios de aceptación:**

1. Given que tengo tareas, When solicito la exportación, Then el sistema genera y descarga un archivo CSV.
2. Given que se genera el CSV, When lo abro, Then cada tarea incluye al menos título, descripción, estado y fecha límite.
3. Given que no tengo tareas, When solicito la exportación, Then el sistema genera un CSV con solo la cabecera o comunica que no hay datos que exportar. (asumido)

---

## Épica / Módulo: Sincronización con Google Calendar

### Story 11

**User story:**
Como usuario autenticado, quiero conectar mi cuenta de Google mediante OAuth, para que FlowSync pueda reflejar mis tareas en mi Google Calendar.

**Criterios de aceptación:**

1. Given que estoy autenticado y sin Google conectado, When inicio la conexión, Then el sistema me lleva al flujo de autorización OAuth de Google.
2. Given que autorizo los permisos en Google, When vuelvo a FlowSync, Then el sistema registra la conexión y almacena los tokens de forma segura.
3. Given que cancelo o rechazo la autorización en Google, When regreso a FlowSync, Then el sistema no queda conectado y me muestra un mensaje claro.
4. Given que mi cuenta ya está conectada a Google, When abro la configuración, Then veo el estado "conectado" y la opción de desconectar.

### Story 12

**User story:**
Como usuario con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en mi Google Calendar y se actualicen al cambiar la fecha, para no tener que copiarlas manualmente.

**Criterios de aceptación:**

1. Given que tengo Google conectado, When creo o guardo una tarea con fecha límite, Then el sistema crea el evento correspondiente en mi Google Calendar.
2. Given que una tarea ya tiene evento en el calendario, When cambio su fecha límite en FlowSync, Then el evento correspondiente en Google Calendar se actualiza.
3. Given que creo una tarea sin fecha límite, When la guardo, Then no se genera evento en Google Calendar.
4. Given que la API de Google no está disponible o devuelve error, When intento sincronizar, Then la tarea se guarda en FlowSync de todas formas y la sincronización se reintenta más tarde, quedando registrada en logs.

### Story 13

**User story:**
Como usuario con Google conectado, quiero que al completar o borrar una tarea su evento en Google Calendar se elimine o marque según corresponda, para mantener el calendario libre de eventos obsoletos.

**Criterios de aceptación:**

1. Given que una tarea con fecha límite tiene un evento en el calendario, When la borro en FlowSync, Then el evento correspondiente se elimina de Google Calendar.
2. Given que una tarea con fecha límite tiene un evento en el calendario, When la marco como `completed`, Then el evento se elimina o se marca según corresponda en Google Calendar.
3. Given que la API de Google falla durante la operación, When completo o borro la tarea, Then el cambio se persiste en FlowSync y la sincronización se reintenta más tarde, registrándose en logs.

### Story 14

**User story:**
Como usuario con Google conectado, quiero desconectar mi cuenta de Google en cualquier momento, para dejar de sincronizar sin perder mis tareas.

**Criterios de aceptación:**

1. Given que tengo Google conectado, When elijo desconectar, Then el sistema revoca/elimina la conexión y deja de sincronizar nuevas operaciones.
2. Given que desconecto mi cuenta de Google, When reviso mis tareas, Then todas las tareas ya creadas siguen existiendo en FlowSync.
3. Given que estoy desconectado, When creo o edito tareas con fecha límite, Then no se generan ni actualizan eventos en Google Calendar.

---

> **Notas de alcance**
> - La **sincronización inversa completa** (editar un evento en Google y que se refleje en la tarea) NO se incluye como story del MVP: el PRD la marca como deseable pero pendiente de un spike técnico antes de comprometer su alcance.
> - Quedan explícitamente **fuera del MVP** y por tanto sin stories: equipos/tareas compartidas, calendarios no-Google (Outlook/iCal), notificaciones push o email, app móvil nativa, etiquetas/proyectos/subtareas y recordatorios configurables más allá de los de Google Calendar.
> - Los ítems marcados `(asumido)` son inferencias razonables no escritas literalmente en el PRD y deben validarse en refinamiento.
