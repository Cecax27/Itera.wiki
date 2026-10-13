# Roadmap

> Roadmap operativo para convertir el MVP en una app funcional. Cada hito tiene un objetivo verificable y tareas concretas que se pueden empezar a picar.

Este roadmap traduce el [Alcance del MVP](./Alcance-del-MVP) en una secuencia de trabajo. **No fija plazos** porque el único usuario actual es el propio desarrollador, que va a su propio ritmo.

## Principios que aplican al roadmap

- **Carrera y fuerza son un solo sistema.** Todo hito que toque planificación debe considerar ambas disciplinas combinadas, no agendas independientes.
- **No sobrescribir planes; registrar cambios.** Toda escritura sobre un plan es un evento en el historial.
- **Modo entrenamiento aislado.** La pantalla de entrenamiento se diseña por separado de la pantalla de planificación; no comparten la misma jerarquía.
- **Explicabilidad de la IA.** Cualquier recomendación automática debe poder justificarse al usuario.
- **Seguridad primero.** Cualquier feature que pueda interpretarse como diagnóstico se marca explícitamente como aviso.

## Cómo leer este roadmap

- **Objetivo**: qué tiene que poder hacer la app al terminar el hito.
- **Capacidades del MVP**: referencia a las seis imprescindibles que cubre.
- **Capas**: qué capas de la arquitectura toca (datos / motor / IA).
- **Tareas**: trabajo concreto que se puede empezar a picar.
- **Pendiente de definir**: huecos que hay que cerrar antes o durante el hito. **No empezar a programar sin cerrarlos**.
- **Criterio de salida**: qué demuestra que el hito está cerrado y se puede pasar al siguiente.

---

## H0 — Bootstrap y andamiaje técnico

**Objetivo**: que la app arranque limpia en Android con Firebase conectado y la estructura de capas en su sitio.

**Capacidades del MVP**: ninguna todavía, pero sienta la base.

**Capas**: infraestructura.

**Tareas**:

- Reemplazar el `App.tsx` por una pantalla de smoke test que llame a `getAuthInstance()` y a `getDbInstance()` y muestre por pantalla que ambos responded. Esto confirma que Firebase está conectado y las claves son correctas.
- Definir la estructura de `src/`: dónde vivirá `domain/` (entidades puras, sin React ni Firebase) y `app/` (UI, navegación, hooks).
- Reemplazar el `.gitignore` si fuera necesario para que incluya artefactos del flujo de desarrollo (no debería, ya está alineado con RN + Expo + Firebase).
- Decidir cómo se inicializa Firebase en testing (probablemente un emulador local, ver pendiente).

**Pendiente de definir**:

- *Por definir*: si vamos a usar Firebase Emulator Suite para desarrollo local (recomendado) o directamente contra el proyecto real `itera-4f63c`.
- *Por definir*: navegación. ¿`@react-navigation/native` (lo más común en RN sin expo-router), `expo-router` (requiere instalar), o un sistema propio mínimo?
- *Por definir*: estructura final de `src/` (probablemente `src/app/` para UI, `src/domain/` para lógica, `src/infrastructure/` ya creada).

**Criterio de salida**:

- `npm run android` arranca la app en un emulador o dispositivo.
- La pantalla de smoke test confirma que `getAuthInstance()` y `getDbInstance()` responden sin error.
- `tsc --noEmit` pasa limpio.

---

## H1 — Perfil y objetivos deportivos

**Objetivo**: el usuario puede crear su perfil deportivo con sus objetivos, disponibilidad semanal, equipamiento, preferencias y restricciones.

**Capacidades del MVP**: 1 (Perfil y objetivos).

**Capas**: datos.

**Tareas**:

- Diseñar el modelo de datos de `profile` y `goals` (campos mínimos: experiencia, objetivos, disponibilidad semanal, equipamiento, restricciones).
- Crear `src/domain/profile/` con entidades puras (TypeScript puro, sin Firebase) y validaciones.
- Crear `src/infrastructure/firebase/repositories/profile.ts` que adapta el dominio al SDK de Firestore.
- Pantallas de onboarding: bienvenida → datos básicos → objetivos → disponibilidad → equipamiento → restricciones → resumen.
- Persistir el perfil en Firestore bajo `users/{userId}/profile`.
- Hook `useProfile()` que carga el perfil desde Firestore y permite actualizarlo.
- Reglas de seguridad de Firestore: solo el usuario autenticado puede leer/escribir su propio `users/{userId}/profile`.

**Pendiente de definir**:

- *Por definir*: campos concretos del modelo de datos (cuántos slots de disponibilidad, qué niveles de experiencia, etc.).
- *Por definir*: si los objetivos son múltiples (`goals[]`) o uno principal + secundarios.
- *Por definir*: política de edición del perfil después del onboarding (libre, o solo ciertos campos).
- *Por definir*: si el primer arranque obliga a completar perfil antes de mostrar cualquier pantalla.

**Criterio de salida**:

- El usuario puede completar el onboarding, cerrar la app, volver a abrirla y ver sus datos persistidos.
- Las reglas de seguridad bloquean el acceso desde otra cuenta.
- Identificar la siguiente pantalla posible en menos de 30 segundos (criterio del briefing).

---

## H2 — Plan semanal (carrera y fuerza)

**Objetivo**: el usuario ve en su semana las sesiones combinadas de carrera y fuerza, con ejercicios, series, repeticiones, descansos y ritmos/intensidades.

**Capacidades del MVP**: 2 (Planificador).

**Capas**: datos + motor.

**Tareas**:

- Diseñar el modelo de datos: `users/{userId}/plans/{planId}` con `sessions[]` para la semana. Cada sesión tiene `discipline` (`running | strength`), ejercicios/bloques, fecha.
- Modelo de `running_session`: distancia objetivo, ritmo objetivo, tipo (intervalos, tempo, fácil, largo).
- Modelo de `strength_session`: ejercicios con series, reps, peso objetivo, descanso.
- Crear el motor de planificación en `src/domain/planning/` (TypeScript puro, testeable sin Firebase).
- Funciones mínimas del motor: generar un plan semanal vacío, asignar sesiones a días según disponibilidad, validar que carrera y fuerza no se pisan en la misma franja.
- UI: pantalla "Plan semanal" con vista de 7 días. Toque a una sesión para ver el detalle.
- Persistir el plan generado en Firestore.

**Pendiente de definir**:

- *Por definir*: reglas formales de progresión (cuánto subir el peso cada semana, cómo aumentar km, etc.). Probablemente se empieza con reglas simples y se iteran.
- *Por definir*: cuántas sesiones por semana como mínimo/máximo.
- *Por definir*: heurística inicial para asignar días (¿días alternos? ¿L-X-V? ¿segun disponibilidad del perfil?).
- *Por definir*: cómo se genera el primer plan (¿reglas fijas? ¿prompt inputado?). En el MVP probablemente reglas fijas; la IA entra en H7.

**Criterio de salida**:

- El usuario ve los 7 días de la semana con sesiones asignadas.
- Toque a una sesión de fuerza muestra ejercicios, series, reps.
- Toque a una sesión de carrera muestra tipo, distancia y ritmo objetivo.
- El plan se persiste y se recarga al cerrar y abrir la app.

---

## H3 — Sesión del día

**Objetivo**: al abrir la app, el usuario ve su sesión recomendada del día con duración estimada, ejecución y propósito.

**Capacidades del MVP**: 3 (Entrenamiento del día, primera cara).

**Capas**: datos + UI.

**Tareas**:

- Pantalla "Hoy" (la principal). Tres bloques según el briefing: entrenamiento recomendado, semana, pequeña muestra de progreso.
- Resolver la sesión del día desde el plan (la sesión cuya fecha coincide con hoy).
- Mostrar propósito de la sesión (campo `purpose` en el modelo de `session`).
- Permitir marcar ejercicios o bloques como completados (estado local por ahora; la persistencia llega en H6).
- Navegación: tres destinos principales (Hoy, Plan, Progreso) más un menú secundario (Perfil, Ajustes).

**Pendiente de definir**:

- *Por definir*: estructura del menú de navegación (tabs inferior, drawer, etc.).
- *Por definir*: qué datos de "progreso" se muestran en la pantalla principal (volumen semanal, racha, distancia acumulada, etc.).
- *Por definir*: acción contextual de "¿Por qué me toca esta sesión?" — en este hito puede ser un texto plano; la versión con IA entra en H7.

**Criterio de salida**:

- Al abrir la app, el usuario ve su sesión del día con propósito y duración estimada.
- Puede marcar ejercicios como completados.
- Identifica la siguiente sesión en menos de 30 segundos.

---

## H4 — Registro de resultados

**Objetivo**: el usuario registra lo planificado y lo realizado, distinguiendo ambos, sin pasos innecesarios.

**Capacidades del MVP**: 4 (Registro de resultados).

**Capas**: datos.

**Tareas**:

- Modelo de `set` (serie de fuerza): peso, reps, esfuerzo percibido.
- Modelo de `run_log`: distancia, ritmo, duración, esfuerzo percibido.
- Persistir bajo `users/{userId}/sessions/{sessionId}/sets/{setId}` y `users/{userId}/sessions/{sessionId}/run_log`.
- Formularios de registro mínimos: pre-rellenar con lo planificado, permitir override fácil.
- Distinguir visualmente entre "lo planeado" y "lo realizado" en cada registro.
- Hooks `useSessionSets()` y `useRunLog()` para cargar y registrar.

**Pendiente de definir**:

- *Por definir*: escala de esfuerzo percibido (1-10, Borg CR10, RPE, etc.).
- *Por definir*: si el registro es por serie individual o por ejercicio completo.
- *Por definir*: si se permite registrar workouts no planificados (free training).

**Criterio de salida**:

- Tras completar una sesión de fuerza, todas las series quedan registradas con peso/reps/esfuerzo.
- Tras completar una sesión de carrera, la distancia y ritmo quedan registrados.
- El usuario registra al menos el 90% de las sesiones realizadas (criterio del briefing, se mide en validación).

---

## H5 — Historial y análisis

**Objetivo**: el usuario consulta sus sesiones anteriores, evolución de marcas, volumen de entrenamiento y progresión de cargas, con comparaciones con sentido por disciplina.

**Capacidades del MVP**: 5 (Historial y análisis).

**Capas**: datos + UI.

**Tareas**:

- Pantalla "Progreso" con tres bloques: carrera, fuerza, cumplimiento.
- Cálculo de métricas derivadas: volumen semanal (fuerza), km semanales (carrera), % de adherencia al plan.
- Gráficas simples: evolución del ritmo medio en carrera (mismo espacio), progresión de carga en ejercicios clave (fuerza).
- Listas de sesiones anteriores filtrables por disciplina y fecha.
- Reglas duras de las gráficas (regla de la wiki Identidad-visual): una gráfica responde una pregunta concreta, las escalas son visibles, no se comparan métricas incompatibles, no se interpreta una sesión como tendencia.

**Pendiente de definir**:

- *Por definir*: qué métricas se priorizan. Mi recomendación inicial:
  - Carrera: km semanales, ritmo medio en sesiones comparables, tendencia a 4 semanas.
  - Fuerza: volumen semanal por grupo muscular, mejor serie por ejercicio, progresión de pesos clave.
- *Por definir*: cómo se elige "sesiones comparables" en carrera (mismo tipo, misma distancia, similar esfuerzo).
- *Por definir*: librería de gráficas (la wiki dice "preferir componentes propios", pero una opción razonable para MVP es `victory-native` o `react-native-svg-charts`).
- *Por definir*: periodicidad del resumen semanal (¿notificación? ¿sección fija en la app?).

**Criterio de salida**:

- El usuario ve su evolución de ritmo en carrera en gráficas claras con escala visible.
- El usuario ve su progresión de peso en al menos un ejercicio de fuerza.
- Las gráficas no comparan métricas incompatibles.

---

## H6 — Modo entrenamiento aislado

**Objetivo**: durante una sesión, la pantalla se simplifica al mínimo: ejercicio al centro, datos de la serie visibles, registrar serie como acción principal.

**Capacidades del objetivo**: 3 (Entrenamiento del día, segunda cara, modo entrenamiento de la wiki Identidad-visual).

**Capas**: UI.

**Tareas**:

- Pantalla "Entrenando" para sesiones de fuerza: un ejercicio, sus parámetros, dos acciones claras (registrar serie, no pude completar).
- Pantalla equivalente para carrera: objetivo, ritmo, tiempo, intensidad, registro.
- Persistir el estado "en entrenamiento" para no perder el contexto si la app se cierra.
- Al terminar, confirmar el resultado y presentar la siguiente serie o ejercicio.
- Acciones secundarias (consultar técnica, añadir nota, informar de molestias) disponibles pero no protagonistas.
- Cumplir las 6 reglas del modo entrenamiento de la wiki Identidad-visual.

**Pendiente de definir**:

- *Por definir*: cómo se manejan los descansos entre series (timer visible, automático, opcional).
- *Por definir*: si se permite modificar peso/reps en tiempo real sin regenerar el plan original (probablemente sí, registrando el cambio en el historial — esta es la decisión clave de "no sobrescribir").
- *Por definir*: comportamiento si el usuario abandona la sesión a mitad.

**Criterio de salida**:

- En mitad de una serie, con el móvil en una mano, el usuario puede registrar la serie en menos de 2 toques.
- Las acciones secundarias no compiten visualmente con "Registrar serie".
- La wiki Identidad-visual se respeta (1 acción principal, espacio en blanco, sin distracciones).

---

## H7 — Asistente que explica y adapta

**Objetivo**: el usuario puede preguntar al asistente sobre su plan y recibir explicaciones. La IA propone cambios ante sesiones completadas, omitidas o cambios de disponibilidad/recuperación, y esos cambios se registran como eventos.

**Capacidades del MVP**: 6 (Asistente que explica y adapta).

**Capas**: IA + motor + datos.

**Tareas**:

- Módulo `src/infrastructure/llm/` (cliente LLM intercambiable: por ahora un proveedor, mañana se puede cambiar).
- Módulo `src/domain/assistant/` con la lógica del proyecto (qué puede preguntar, qué puede proponer, qué límites tiene).
- Pantalla de chat (accesible mediante acción contextual, no como panel fijo en la pantalla principal — esto viene de la wiki Identidad-visual).
- Acción contextual "¿Por qué me toca esta sesión?" en la pantalla principal y en la sesión del día.
- Motor de reglas para adaptar el plan: si el usuario perdió una, cambió el plan a última hora o reporta fatiga, el asistente propone un plan alternativo.
- Persistir todos los cambios propuestos bajo `users/{userId}/planChanges/{changeId}` con: estado previo, estado nuevo, motivo, fuente (usuario / asistente), timestamp.
- Limitar el adaptador a "datos conocidos, estimaciones e incertidumbre" en cada respuesta (regla del briefing).

**Pendiente de definir**:

- *Por definir*: proveedor de LLM para el MVP. La capa de IA debe ser intercambiable. Opciones razonables para empezar: OpenAI, Anthropic, Gemini, o un modelo open-source vía Ollama local si el móvil lo soporta.
- *Por definir*: formato exacto del evento en `planChanges` (campos, validaciones).
- *Por definir*: prompts y herramientas que verá el LLM (lista de tools que puede llamar).
- *Por definir*: comportamiento cuando el LLM no está disponible (¿el motor de planificación propone reglas fijas en su lugar?).
- *Por definir*: señales de alarma concretas que disparan el modo seguro (dolor persistente, indicadores de sobreentrenamiento). Esto es un límite duro del producto.
- *Por definir*: si el asistente puede modificar ejercicios concretos o solo sugiere reordenar/reemplazar sesiones.

**Criterio de salida**:

- El usuario puede preguntar "¿Por qué me toca esta sesión hoy?" y recibe una respuesta basada en su plan y su historial.
- Si el usuario marca una sesión como omitida, el asistente propone una adaptación coherente con su estado.
- Cada cambio propuesto se registra en `planChanges` con motivo y datos que lo motivaron.
- Si el LLM no está disponible, la app sigue funcionando con el plan actual sin romperse.
- La IA no da recomendaciones que crucen el límite de seguridad (diagnóstico, sustituto de profesional sanitario).

---

## Pendientes globales (afectan a varios hitos)

- **Tests**: framework, ubicación, cobertura mínima. Mi recomendación: Vitest para `src/domain/` (lógica pura, testeable sin RN), React Native Testing Library para componentes cuando llegue el momento.
- **Internacionalización**: aunque el idioma del MVP es español, conviene diseñar el copy desde el principio con `i18n` para no tener que refactorizar después.
- **Accesibilidad**: áreas táctiles mínimas (44-48 px), contraste WCAG, soporte de lector de pantalla. La skill `visual-identity` ya recoge parte.
- **Tema oscuro**: la app debe soportarlo (`userInterfaceStyle: "automatic"` ya está en `app.json`); queda pendiente verificar en cada pantalla.
- **Manejo de errores y estados de carga**: cada pantalla debe contemplar loading, error y vacío desde el principio.

---

## Validación del roadmap completo

Criterios del briefing que validan que el MVP funciona:

- Alcanzar al menos un 80% de sesiones realizadas vs. planificadas durante cuatro semanas (con ajustes justificados).
- Poder identificar la siguiente sesión en menos de 30 segundos.
- Registrar al menos el 90% de las sesiones realizadas.
- Poder explicar el propósito de las sesiones principales.
- Que los cambios propuestos resulten comprensibles y aplicables.
- Mantener el uso durante cuatro semanas sin depender de reconstruir manualmente el contexto.

Cuando se cumplan estos seis criterios, el MVP está validado y se puede empezar a pensar en el segundo perfil de usuario o en la apertura a más deportistas.