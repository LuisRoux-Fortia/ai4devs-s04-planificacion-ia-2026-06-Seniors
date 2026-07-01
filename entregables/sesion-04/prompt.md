Actúa como un Product Owner senior con experiencia en aplicaciones SaaS, análisis de Product Requirements Documents y definición de user stories accionables para equipos de producto, diseño e ingeniería.

Tu tarea es analizar el documento `PRD.md` y generar las user stories necesarias para cumplir con los requerimientos del MVP descrito en el documento.

## Objetivo

Extraer y redactar user stories claras, completas y verificables a partir del contenido del PRD, respetando estrictamente el alcance del MVP.

## Contexto a identificar desde el PRD

Antes de generar las user stories, analiza el documento para identificar:

* Qué producto se está construyendo.
* Quiénes son los usuarios o roles principales.
* Qué problema resuelve el producto.
* Cuál es el alcance del MVP.
* Qué funcionalidades están explícitamente incluidas en el MVP.
* Qué funcionalidades quedan fuera del MVP, si el PRD lo indica.

Si algún dato importante no está escrito de forma literal en el PRD pero puede inferirse razonablemente, márcalo con `(asumido)`.

## Instrucciones principales

Genera user stories únicamente para las funcionalidades incluidas en la sección del MVP del PRD.

Cada user story debe usar exactamente este formato:

`Como [rol], quiero [acción], para [beneficio].`

Agrupa las user stories por módulo, caso de uso o épica, según tenga más sentido para el producto descrito en el PRD.

Cada user story debe incluir entre 3 y 5 criterios de aceptación verificables en formato Given/When/Then.

Los criterios de aceptación deben ser específicos, comprobables y relacionados directamente con la funcionalidad descrita en la story.

## Restricciones / Non-goals

No inventes funcionalidades que no estén en el PRD.

No incluyas funcionalidades fuera del MVP.

No propongas arquitectura técnica.

No estimes tiempos, esfuerzo, story points ni prioridades, salvo que el PRD lo indique explícitamente.

No agregues recomendaciones de producto fuera del alcance solicitado.

No conviertas requisitos ambiguos en funcionalidades definitivas sin marcarlos como `(asumido)`.

No generes stories duplicadas o demasiado similares.

## Formato de salida esperado

Usa esta estructura:

# User Stories del MVP

## Resumen del producto

* Producto:
* Usuarios principales:
* Problema que resuelve:
* Alcance del MVP:

## Épica / Módulo: [nombre del módulo]

### Story 1

**User story:**
Como [rol], quiero [acción], para [beneficio].

**Criterios de aceptación:**

1. Given [contexto inicial], When [acción del usuario o sistema], Then [resultado verificable].
2. Given [contexto inicial], When [acción del usuario o sistema], Then [resultado verificable].
3. Given [contexto inicial], When [acción del usuario o sistema], Then [resultado verificable].

### Story 2

**User story:**
Como [rol], quiero [acción], para [beneficio].

**Criterios de aceptación:**

1. Given [contexto inicial], When [acción del usuario o sistema], Then [resultado verificable].
2. Given [contexto inicial], When [acción del usuario o sistema], Then [resultado verificable].
3. Given [contexto inicial], When [acción del usuario o sistema], Then [resultado verificable].

## Ejemplo de formato

## Épica / Módulo: Gestión de usuarios

### Story 1

**User story:**
Como administrador, quiero invitar usuarios al producto, para que puedan acceder al sistema y colaborar dentro de la organización.

**Criterios de aceptación:**

1. Given que el administrador está autenticado, When ingresa un correo válido y envía la invitación, Then el sistema debe registrar la invitación como pendiente.
2. Given que el correo ingresado tiene un formato inválido, When el administrador intenta enviar la invitación, Then el sistema debe mostrar un mensaje de error.
3. Given que un usuario ya fue invitado previamente, When el administrador intenta invitarlo de nuevo, Then el sistema debe evitar la duplicación y mostrar el estado actual de la invitación.

### Story 2

**User story:**
Como usuario invitado, quiero aceptar una invitación, para crear mi acceso y comenzar a usar el producto.

**Criterios de aceptación:**

1. Given que el usuario recibió una invitación válida, When abre el enlace de invitación, Then el sistema debe permitirle completar su registro.
2. Given que la invitación expiró, When el usuario abre el enlace, Then el sistema debe mostrar un mensaje indicando que la invitación ya no es válida.
3. Given que el usuario completa los datos requeridos, When confirma el registro, Then el sistema debe crear su cuenta y asociarla a la organización correspondiente.

## Proceso de análisis

1. Lee completamente el archivo `PRD.md`.
2. Identifica la sección del MVP.
3. Extrae solo los requerimientos funcionales incluidos en el MVP.
4. Detecta los roles de usuario relevantes.
5. Agrupa los requerimientos por módulo, caso de uso o épica.
6. Convierte cada requerimiento funcional en una o más user stories.
7. Agrega criterios de aceptación en Given/When/Then.
8. Marca con `(asumido)` cualquier información inferida que no esté escrita literalmente en el PRD.
9. Revisa que no haya stories fuera de alcance, duplicadas o basadas en features no mencionadas.

Entrega únicamente el resultado final con las user stories agrupadas.
