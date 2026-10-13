# Arquitectura conceptual

> Esta página describe las **tres responsabilidades** que la arquitectura debe mantener separadas. No fija stack, framework ni organización de carpetas: eso se decidirá más adelante.

## Visión general

Como la IA será un entrenador que recuerda y adapta, la arquitectura conceptual debe separar tres responsabilidades claramente diferenciadas.

## Las tres capas

### 1. Datos deportivos

Guarda objetivos, planes, sesiones, resultados e historial de cambios.

**Punto clave**: la información persistente **no debe depender** de la memoria de una conversación. Si la IA olvida, los datos siguen ahí.

### 2. Motor de planificación

Gestiona calendarios, estructura de sesiones, reglas de progresión y validaciones.

**Punto clave**: mantiene el plan coherente incluso cuando la IA propone cambios. La IA sugiere, el motor decide si la sugerencia encaja con el resto del plan.

### 3. Capa de inteligencia artificial

Interpreta el contexto, explica recomendaciones, responde preguntas y propone adaptaciones dentro de límites definidos.

**Punto clave**: opera **dentro de límites de seguridad** (ver [Principios de producto](./Principios-de-producto)).

## Por qué importa esta separación

- Permite que la aplicación no quede atada a un único proveedor de IA.
- Facilita evaluar otros modelos más adelante.
- Permite mantener el historial deportivo aunque cambie el proveedor de IA.
- Permite que el motor de planificación funcione aunque la IA esté apagada o no disponible.

---

## Pendiente de definir

- *Por definir*: cómo se aísla la IA del código de dominio (interfaz, adapter, contrato).
- *Por definir*: dónde vive cada capa (monolito modular, servicios, librería + app).
- *Por definir*: cómo se sincroniza el motor de planificación con la IA cuando hay propuestas de cambio.
- *Por definir*: reglas formales de progresión que vivirá el motor de planificación.

## Stack confirmado (octubre 2026)

- **Plataforma objetivo**: Android. No hay versión web por ahora.
- **Framework móvil**: React Native con Expo.
- **Versión de Expo SDK**: 53.
- **Cliente Firebase en React Native**: Firebase JS SDK oficial (compatible con Expo Go).
- **Persistencia y autenticación**: Firebase — Firestore como base de datos y Authentication para identidad.
- **Estructura del proyecto**: archivos en la raíz del repo. No es monorepo.

### Pendiente de definir sobre el stack

- *Por definir*: gestión de configuración sensible (`google-services.json`, claves API, qué se commitea y qué no). Defaults razonables mientras tanto:
  - `google-services.json` siempre fuera del repo.
  - Claves públicas de Firebase en `.env` con prefijo `EXPO_PUBLIC_` (Expo las expone al bundle del cliente).
  - `.env.example` sí se commitea como plantilla.
- *Por definir*: método de inicialización del proyecto Expo (`expo init` vs. plantilla manual).