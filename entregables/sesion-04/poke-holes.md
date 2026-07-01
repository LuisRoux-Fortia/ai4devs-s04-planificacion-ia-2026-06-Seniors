# Poke-holes — Story 2 (Onboarding / pantalla de bienvenida)

> **Patrón "AI as poke-holes":** le pedí a la IA que criticara una de sus propias user stories buscando gaps, supuestos implícitos y edge cases reales. La story analizada es la Story 2 del backlog.

**Story original bajo análisis:**

> **User story:** Como usuario recién registrado, quiero llegar a una pantalla de bienvenida (onboarding mínimo), para entender en una frase qué hace FlowSync y ser invitado a crear mi primera tarea.
>
> **AC:**
> 1. Given que completé el registro exitosamente, When accedo por primera vez, Then el sistema muestra una pantalla de bienvenida con una frase que explica qué hace FlowSync.
> 2. Given que estoy en la pantalla de bienvenida, When la visualizo, Then incluye una invitación o acción visible para crear mi primera tarea.
> 3. Given que uso la acción de crear la primera tarea desde la bienvenida, When la selecciono, Then el sistema me lleva al flujo de creación de tarea.

---

## Hallazgos

### 1. No se define qué pasa "la segunda vez" — ¿la bienvenida es one-shot o recurrente? (gap + supuesto implícito)

El AC1 dice "cuando accedo por primera vez", pero ninguna condición define el comportamiento en accesos posteriores. Si el onboarding se muestra en cada login se vuelve molesto (contradice el valor "simplicidad" del perfil de usuario); si nunca se vuelve a mostrar, hay que persistir un flag de "onboarding visto". La story no especifica dónde vive ese estado ni cómo se marca como completado.
**Edge case concreto:** un usuario que se registra, ve la bienvenida, cierra el navegador **sin crear tarea** y vuelve a entrar mañana — ¿ve la bienvenida otra vez o cae directo en el estado vacío del listado (Story 5, AC3)? El PRD no lo aclara y las dos stories se solapan sin una regla de precedencia.

### 2. Solapamiento no resuelto con el "estado vacío" del listado (gap de diseño entre stories)

La Story 5 (AC3) ya define un estado vacío "con una invitación a crear la primera tarea" para cuentas nuevas. La Story 2 define una pantalla de bienvenida "que invita a crear la primera tarea". Son dos superficies distintas con el mismo objetivo y potencialmente el mismo CTA. No está definido si son la misma pantalla, dos pasos consecutivos, o una redundancia. Riesgo de que ingeniería construya dos veces lo mismo o de que QA no sepa cuál validar.

### 3. La story asume que el registro autentica automáticamente (supuesto implícito no verificado)

El AC1 encadena "completé el registro exitosamente → accedo por primera vez → veo la bienvenida", asumiendo que tras el registro el usuario queda logueado. El PRD (§3.1) dice que la sesión se mantiene por tokens de acceso, pero **no afirma explícitamente que el registro genere sesión automáticamente** — podría requerir un login manual posterior. Si ese supuesto es falso, el flujo de bienvenida arranca en el momento equivocado. Esto debería ser un `(asumido)` explícito o un AC de la Story 1.

### 4. No hay forma de salir/omitir la bienvenida sin crear tarea (edge case de UX + accesibilidad)

Los tres AC solo contemplan el "camino feliz": el usuario lee y crea su primera tarea. No existe un AC para "quiero cerrar/omitir la bienvenida e ir directo a la app" (p. ej. un usuario que solo quiere conectar Google Calendar primero, o explorar). Sin una salida explícita, la pantalla puede convertirse en un callejón. Tampoco hay AC de accesibilidad/responsive, pese a que el PRD exige interfaz usable en móvil (§4) — la bienvenida es la primera pantalla que ve el usuario y es justo donde más importa.

### 5. "Una frase que explica qué hace FlowSync" no es verificable de forma objetiva (criterio no comprobable)

El AC1 exige "una frase que explica qué hace FlowSync", pero no aporta el copy concreto ni un criterio medible (¿qué cuenta como "explica"? ¿una frase, un párrafo?). QA no puede pasar/fallar este AC de forma determinista sin el texto aprobado. Además, el criterio de éxito del MVP (§6: "≥40% conectan Google Calendar") sugiere que la bienvenida debería también sembrar la propuesta de valor diferenciadora (la sincronización con Calendar), algo que la story ignora por completo — la bienvenida solo empuja a "crear una tarea", no a conectar Google.

---

## Resumen

De 5 hallazgos, los más accionables antes de estimar la story son el **#1** (regla de recurrencia + persistencia del flag) y el **#2** (resolver el solapamiento con el estado vacío de la Story 5), porque cambian el alcance real de la implementación. El **#3** debería promoverse a un `(asumido)` explícito o resolverse en la Story 1. El **#5** bloquea el testeo objetivo hasta tener copy aprobado.
