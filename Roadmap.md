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

## H0 — Bootstrap y andamiaje técnico ✅

**Objetivo**: que la app arranque limpia en Android con Firebase conectado y la estructura de capas en su sitio.

**Capacidades del MVP**: ninguna todavía, pero sienta la base.

**Capas**: infraestructura.

**Estado**: cerrado (octubre 2026). Tres capas creadas (`src/app/`, `src/domain/`, `src/infrastructure/firebase/`), navegación mínima con `@react-navigation/native`, smoke test de Firebase en `TodayScreen`, emulador opcional detrás de `EXPO_PUBLIC_USE_FIREBASE_EMULATOR`, Vitest configurado con alias `@/*` y entorno `node` por defecto, scripts `npm test`, `npm run test:watch` y `npm run emulator` añadidos.

---

## H1 — Perfil y objetivos deportivos ✅

**Objetivo**: el usuario puede crear su perfil deportivo con sus objetivos, disponibilidad semanal, equipamiento, preferencias y restricciones.

**Capacidades del MVP**: 1 (Perfil y objetivos).

**Capas**: datos.

**Estado**: cerrado (octubre 2026).

- Modelo de datos con objetivo principal + secundarios, experiencia en tres niveles, disponibilidad semanal por franjas, equipamiento como checklist de 10 IDs y restricciones con lesiones + notas.
- Dominio puro (`src/domain/profile/`) con tipos, validadores (`validateProfile`, `createProfile`), factories (`emptyAvailability`, `emptyEquipment`, `emptyRestrictions`), interfaz `ProfileRepository` y 18 tests Vitest.
- Implementación de Firestore (`src/infrastructure/firebase/repositories/profileRepository.ts`) que persiste bajo `users/{userId}/profile/main` y valida al leer para tolerar documentos legacy.
- Hook `useProfile()` con sign-in anónimo automático en desarrollo, carga vía `onAuthStateChanged`, save y refresh.
- Flujo de onboarding de 8 pasos (bienvenida, datos básicos, objetivo principal, secundarios, disponibilidad, equipamiento, restricciones, resumen) que bloquea la app hasta completarse.
- Reglas de seguridad en `firestore.rules`: cada usuario accede solo a `users/{uid}/*`, todo lo demás denegado.
- Auth provisional: `signInDevAnonymously()` para que el primer usuario use la app sin login hasta que se implemente el flujo real.

---

## H2 — Plan semanal (carrera y fuerza) ✅

**Objetivo**: el usuario ve en su semana las sesiones combinadas de carrera y fuerza, con ejercicios, series, repeticiones, descansos y ritmos/intensidades.

**Capacidades del MVP**: 2 (Planificador).

**Capas**: datos + motor.

**Estado**: cerrado (octubre 2026).

- Modelo de datos: `users/{uid}/plans/current` (un único plan activo en el MVP).
- Tipos: `Plan`, `PlanConfig`, `RunBlock`, `RunSession`, `StrengthExercise`, `StrengthSession`, `Session` (unión discriminada por discipline).
- Motor puro `src/domain/planning/generator.ts`:
  - `generatePlan(profile, config, now)`: plan semanal completo.
  - `assignSessionsToDays`: respeta no consecutivos en strength, no carrera tras strength intensa, una sesión por día.
  - `pickAlternates`: reserva días alternos para strength.
  - Fallback documentado: si no caben todas las sesiones, recorta strength antes de pasarlas al asignador.
  - 18 tests Vitest.
- Configuración por defecto: 3-5 sesiones por semana, 45 min/sesión, distribuidas según objetivo principal (60/40).
- `firestorePlanRepository` con `users/{uid}/plans/current`.
- Hook `usePlan` (load / generateFromProfile / refresh).
- `PlanScreen` muestra 7 días con su sesión o 'Descanso'.
- `RootStack` ahora con bottom-tabs (Hoy, Plan, Ajustes).
- Generación automática al confirmar el onboarding.

---

## H3 — Sesión del día ✅

**Objetivo**: al abrir la app, el usuario ve su sesión recomendada del día con duración estimada, ejecución y propósito.

**Capacidades del MVP**: 3 (Entrenamiento del día, primera cara).

**Capas**: datos + UI.

**Estado**: cerrado (octubre 2026).

- Dominio (`src/domain/planning/today.ts`):
  - `weekDayOf(dateIso)` mapea ISO a WeekDay.
  - `getTodaySessions(plan, dateIso)` devuelve las sesiones del día (vacío = descanso).
  - `getNextSession(plan, dateIso)` busca la siguiente sesión recorriendo la semana.
  - `computeWeekProgress(plan)` resume total, counts por disciplina y km totales.
  - 10 tests Vitest cubriendo casos normales y bordes.
- UI (`TodayScreen`):
  - Encabezado con día actual + resumen compacto de la semana (1 línea).
  - Sesión del día con propósito bajo el título, detalles (ejercicios para fuerza, bloques para carrera).
  - Si es descanso: card con "Hoy descansas" y la próxima sesión.
  - Botón "Empezar" como acción principal (el flujo real de inicio de sesión llega en H6).
- Navegación con bottom-tabs (Hoy, Plan, Ajustes) resuelta en H2.

---

## H4 — Registro de resultados ✅

**Objetivo**: el usuario registra lo planificado y lo realizado, distinguiendo ambos, sin pasos innecesarios.

**Capacidades del MVP**: 4 (Registro de resultados).

**Capas**: datos.

**Estado**: implementado (octubre 2026). El registro se abre desde Hoy y Plan; sus resultados se guardan en Firestore, pero todavía no hay una pantalla de historial. La consulta de sesiones anteriores corresponde a H5.

- Dominio (`src/domain/training/`): metadatos de sesión, resultado por serie y registro de carrera; RPE entero de 1 a 10.
- Persistencia en `users/{userId}/sessions/{sessionId}`; series en `sets/{setId}` y carrera en `run_log/result`. La sesión conserva su origen, fecha y, si estaba planificada, una instantánea de lo previsto.
- Formularios accesibles desde Hoy y Plan. En fuerza, cada serie registra peso, repeticiones y RPE; en carrera, distancia, duración, ritmo calculado y RPE.
- Los valores previstos se muestran separados de los realizados y se pueden ajustar sin sobrescribir el plan.
- Hooks `useSessionSets()` y `useRunLog()` para cargar y registrar resultados.
- Se admiten sesiones libres en carrera o fuerza; quedan identificadas como `source: "free"` y sin sesión planificada asociada.
- Validado con `npm run typecheck`, tests de dominio y exportación Android de Expo.

**Decisiones cerradas**:

- Esfuerzo percibido: RPE 1–10 (1 = muy fácil; 10 = esfuerzo máximo).
- Fuerza: registrar cada serie individualmente.
- Sesiones no planificadas: sí, se permiten como sesiones libres.

**Criterio de salida**:

- Tras completar una sesión de fuerza, todas las series quedan registradas con peso/reps/esfuerzo.
- Tras completar una sesión de carrera, la distancia y ritmo quedan registrados.
- El usuario registra al menos el 90% de las sesiones realizadas (criterio del briefing, se mide en validación de uso).

---

## H5 — Historial y análisis ✅

**Objetivo**: el usuario consulta sesiones anteriores con sus resultados reales y entiende un resumen semanal compacto de su actividad y adherencia.

**Capacidades del MVP**: 5 (Historial y análisis).

**Capas**: datos + UI.

**Estado**: implementado (octubre 2026). La pantalla Progreso muestra el resumen semanal y el historial; los resultados pueden filtrarse por disciplina y periodo. Ajustes queda como acceso secundario desde Progreso.

- Pantalla `ProgressScreen` con una sección fija de resumen semanal y una lista virtualizada de entrenamientos registrados.
- Métricas semanales: distancia real de carrera (planificada y libre), volumen de fuerza (`peso × repeticiones`) y adherencia a las sesiones planificadas.
- Historial filtrable por disciplina (todo, carrera, fuerza) y periodo (esta semana, últimos 30 días, todo).
- Cada elemento muestra fecha, origen (planificado/libre) y resultado realizado; carrera incluye distancia, ritmo, duración y RPE, fuerza incluye series, volumen y RPE medio.
- El usuario puede eliminar un registro desde Progreso con confirmación. Se borran el documento de sesión y sus resultados subordinados; el plan semanal no se modifica.
- La adherencia solo se calcula cuando el plan activo corresponde a la semana actual. Cuenta una sesión de carrera con resultado guardado y una sesión de fuerza cuando están registradas todas las series previstas. Las sesiones libres contribuyen a las métricas de carga, no a la adherencia.
- Ajustes deja de ser una pestaña principal y se abre como pantalla secundaria desde el icono de configuración en Progreso.
- Validado con pruebas de filtros/agregaciones, `npm run typecheck` y exportación Android de Expo.

**Decisiones cerradas**:

- Resumen deliberadamente mínimo: km de carrera, volumen de fuerza y adherencia al plan.
- Sin gráficas en H5. `victory-native` no se incorpora; la visualización de tendencias se pospone.
- La comparación de ritmos de carrera (tipo de sesión y distancia dentro de ±20%) queda aplazada junto con las gráficas.
- El resumen es una sección fija en Progreso; no se envían notificaciones.
- Navegación principal: Hoy, Plan y Progreso; Ajustes es secundario.

**Criterio de salida**:

- El usuario puede revisar entrenamientos registrados y filtrar por disciplina y periodo.
- El usuario puede eliminar un registro y este deja de contribuir al historial, volumen y adherencia.
- El resumen muestra los kilómetros y el volumen real de la semana, además de la adherencia cuando hay un plan activo para esa semana.
- Las sesiones libres no alteran el plan ni se cuentan como sesiones planificadas realizadas.

---

## H6 — Modo entrenamiento aislado ✅

**Objetivo**: durante una sesión, la pantalla se simplifica al mínimo: ejercicio al centro, datos de la serie visibles, registrar serie como acción principal.

**Capacidades del objetivo**: 3 (Entrenamiento del día, segunda cara, modo entrenamiento de la wiki Identidad-visual).

**Capas**: datos + UI.

**Estado**: implementado (octubre 2026). La sesión se inicia desde Hoy y ocupa una pantalla aislada de las pestañas de planificación. El estado y la posición se guardan en el documento de sesión de Firestore para reanudar tras volver a la app.

- Fuerza: un ejercicio y una serie a la vez; registrar resultado o marcar la serie omitida. Los overrides de peso/repeticiones quedan como realizados y no cambian la prescripción del plan.
- Carrera: objetivo y bloques previstos visibles; al terminar, registrar distancia, duración, RPE y ritmo calculado.
- El progreso (estado, ejercicio/serie actual y descanso) se persiste bajo `users/{uid}/sessions/{sessionId}`; al volver se ofrece continuar o cerrar como incompleta.
- El descanso es opcional: se muestra la duración prevista y se puede iniciar u omitir un temporizador manual; no avanza automáticamente.
- Una serie omitida queda registrada explícitamente, sin inventar peso, repeticiones ni esfuerzo, y permite continuar con la siguiente.
- Validado con pruebas de transición de estado, `npm run typecheck`, tests y exportación Android de Expo.

**Decisiones cerradas**:

- Temporizador de descanso opcional y manual, sin avance automático.
- Se permiten ajustes por serie; se guardan como resultado realizado y se conserva intacto lo planificado.
- "No pude completar" registra la serie como omitida y continúa.
- Si la app queda en segundo plano o se pausa, el usuario puede reanudar desde el mismo punto o terminar la sesión como incompleta; los resultados previos se conservan.

**Criterio de salida**:

- Con los datos de la serie introducidos, el usuario puede registrarla con una acción principal.
- Las acciones secundarias no compiten visualmente con "Registrar serie".
- Una sesión interrumpida puede reanudarse o cerrarse como incompleta sin perder resultados.
- La wiki Identidad-visual se respeta (1 acción principal, espacio en blanco, sin distracciones).

---

## H7 — Asistente que explica y adapta ✅

**Objetivo**: el usuario puede preguntar al asistente sobre su plan y recibir explicaciones. La IA propone cambios ante sesiones completadas, omitidas o cambios de disponibilidad/recuperación, y esos cambios se registran como eventos.

**Capacidades del MVP**: 6 (Asistente que explica y adapta).

**Capas**: IA + motor + datos.

**Estado**: implementado y desplegado (octubre 2026). Las Functions `askAssistant`, `testOpenAIConnection` y `resolvePlanChange` corren en `us-central1`; la prueba de conexión funciona con una API key individual configurada desde Ajustes.

- `src/infrastructure/llm/` expone un contrato de asistente intercambiable. Primera integración: OpenAI desde Firebase Functions Node 22; cada usuario elige un modelo disponible tras probar su clave.
- Cada usuario introduce su API key y modelo en Ajustes. La clave se guarda en Android SecureStore y se envía de forma transitoria a Functions; no se guarda en Firestore, Secret Manager ni en el bundle Expo.
- El botón de prueba consulta los modelos disponibles de OpenAI y permite seleccionar uno para esa cuenta/dispositivo.
- `src/domain/assistant/` contiene la detección conservadora de señales de alarma y un fallback determinista.
- `AssistantScreen` se abre mediante la acción contextual "¿Por qué me toca esta sesión?" desde Hoy; no hay pestaña de chat fija.
- El backend lee solo el perfil deportivo, el plan actual y el historial reciente del uid autenticado. No envía nombre, correo ni uid al proveedor.
- Herramientas permitidas: cargar contexto deportivo y producir una propuesta estructurada. No hay herramientas para escribir el plan ni llamadas arbitrarias a Firestore.
- Las propuestas pueden mover, añadir, quitar o reemplazar sesiones y ajustar ejercicios/cargas. El motor valida disponibilidad, número de sesiones y reglas básicas de convivencia entre carrera y fuerza.
- `users/{userId}/planChanges/{changeId}` conserva `previousPlan`, `proposedPlan`, motivo, fuente, estado (`proposed`/`accepted`/`rejected`) y fechas. El plan activo solo cambia tras una aceptación explícita; las reglas de Firestore impiden que el cliente escriba directamente en `planChanges`.
- Si OpenAI falla, el plan queda intacto y se muestra una respuesta etiquetada como regla del motor; no se presenta como respuesta de IA.
- El filtro de seguridad funciona en cliente y servidor: dolor/lesión, dolor torácico, mareo/desmayo, falta de aire inusual y enfermedad aguda detienen las propuestas; el asistente no diagnostica.

**Decisiones cerradas**:

- Proveedor: OpenAI mediante Cloud Functions, con clave y modelo configurados por usuario.
- El asistente lee perfil, plan e historial, y solo propone. El usuario acepta/rechaza; cada estado queda auditado.
- Se permiten propuestas sobre sesiones, ejercicios y cargas, sin sobrescribir el snapshot anterior.
- Fallback del motor visible y sin cambios automáticos.
- Señales de seguridad conservadoras y respuestas sin diagnóstico.

**Pendiente**:

- Validar en uso que las propuestas sean claras, aplicables y seguras; ajustar prompts/modelo si hace falta.

### Despliegue a Firebase Blaze

1. En Firebase Console, cambia el proyecto `itera-4f63c` al plan Blaze y configura una cuenta de facturación. Las invocaciones de Functions se facturan al proyecto; el consumo de OpenAI se factura a cada usuario según la API key que introduce en su dispositivo.
2. Instala Firebase CLI y autentícate: `npm install -g firebase-tools` y `firebase login`.
3. Desde la raíz del repo, instala dependencias de Functions: `npm --prefix functions install`.
4. Revisa la compilación: `npm --prefix functions run typecheck` y `npm --prefix functions run build`.
5. Despliega el backend al proyecto correcto: `firebase deploy --project itera-4f63c --only functions`. El `predeploy` de `firebase.json` compila Functions automáticamente.
6. Comprueba el despliegue con `firebase functions:list --project itera-4f63c`.
7. En la app, cada usuario abre **Ajustes → Asistente con IA**, introduce su propia API key, pulsa **Probar conexión** y elige un modelo. La clave se guarda en Android SecureStore y se envía de forma transitoria a la Function; no se crea una clave global en Firebase ni se usa `firebase functions:secrets:set`.

El buildpack necesita `@google-cloud/functions-framework` como dependencia directa de `functions/package.json`; si hiciera falta añadirla, ejecuta `pnpm --dir functions add @google-cloud/functions-framework` (no desde la raíz Expo).

Si Cloud Build falla con `ERR_PNPM_IGNORED_BUILDS`, `functions/pnpm-workspace.yaml` aprueba únicamente los postinstall de `@firebase/util` y `protobufjs`; valida la configuración con `pnpm install --frozen-lockfile` desde `functions/` y vuelve a desplegar. No apruebes scripts de paquetes adicionales sin revisarlos.

### Emulador local

`npm run emulator` levanta Auth, Firestore (`8082`) y Functions; **no** arranca Storage porque el MVP no lo usa. Requiere Firebase CLI y Java 21+. El emulador escucha en `127.0.0.1`, así que para probar desde un móvil físico hace falta una red privada o un túnel; en ese caso configura `EXPO_PUBLIC_USE_FIREBASE_EMULATOR=true` y `EXPO_PUBLIC_FIREBASE_EMULATOR_HOST` con la dirección accesible desde el teléfono.

Para desarrollo local se usa `npm run emulator` (Firebase CLI y Java instalados); la API key se introduce igualmente desde Ajustes y solo se conserva en SecureStore del dispositivo.

**Criterio de salida**:

- El usuario puede preguntar "¿Por qué me toca esta sesión hoy?" y recibe una respuesta basada en su plan y su historial.
- Si el usuario marca una sesión como omitida, el asistente propone una adaptación coherente con su estado.
- Cada propuesta queda en `planChanges` con motivo, snapshots anterior/nuevo y estado; el plan actual solo cambia después de aceptarla.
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
