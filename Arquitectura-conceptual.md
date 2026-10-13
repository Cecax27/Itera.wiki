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
- **Versión de Expo SDK**: 57 (la 53 fue inicialmente propuesta, pero `create-expo-app@latest` instaló la más reciente).
- **Cliente Firebase en React Native**: Firebase JS SDK oficial (compatible con Expo Go).
- **Persistencia y autenticación**: Firebase — Firestore como base de datos y Authentication para identidad.
- **Estructura del proyecto**: archivos en la raíz del repo. No es monorepo.
- **applicationId Android**: `com.bitabit.itera`.
- **Lenguaje**: TypeScript con `strict: true`. Path alias `@/*` apunta a `src/*`.

### Estructura del código

```
.
├── app.json                  # Configuración Expo (nombre, slug, scheme, iconos, paquete Android)
├── index.ts                  # Punto de entrada: registra src/App como componente raíz
├── package.json              # Dependencias y scripts (start, ios, android, typecheck, lint)
├── tsconfig.json             # Extiende expo/tsconfig.base con strict + path alias @/* → src/*
├── .env.example              # Variables públicas EXPO_PUBLIC_FIREBASE_* (plantilla, sí se commitea)
├── assets/                   # Iconos y splash por defecto
└── src/
    ├── App.tsx               # Componente raíz de la app
    └── infrastructure/       # Aísla dependencias externas del dominio
        └── firebase/         # Único punto de la app que importa 'firebase/*'
            ├── config.ts     # Lee EXPO_PUBLIC_* y asegura que están todas
            ├── client.ts     # Singleton Firebase (Auth + Firestore) con persistencia AsyncStorage
            └── index.ts      # Re-exports públicos del módulo
```

### Principios de arquitectura ya implementados

- **Capa de infraestructura aislada**: el resto de la app solo puede importar desde `src/infrastructure/firebase/`, nunca directamente desde `firebase/app`, `firebase/auth` o `firebase/firestore`. Esto facilita cambiar de backend en el futuro.
- **Variables de entorno públicas con prefijo `EXPO_PUBLIC_`**: las claves de Firebase son identificadores públicos, así que pueden vivir en el bundle del cliente. `.env` está ignorado por `.gitignore`.
- **TypeScript estricto** en todo el código.

### Pendiente de definir

- *Por definir*: reglas de seguridad de Firestore (cómo limitar acceso por usuario, qué colecciones son privadas vs. compartidas).
- *Por definir*: modelo de datos de dominio (entidades, agregados, validaciones). Vive en código, no en reglas de Firestore.
- *Por definir*: capa de IA (cliente LLM, prompts, herramientas).
- *Por definir*: motor de planificación (reglas de progresión, validaciones, calendario).
- *Por definir*: estructura de `src/` para dominio (probablemente `src/domain/` y `src/app/` para separar lógica de UI).
- *Por definir*: tests (framework, ubicación, cobertura mínima).