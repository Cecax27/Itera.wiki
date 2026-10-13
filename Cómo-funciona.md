# Cómo funciona

> Esta página describe el flujo principal de uso. Cada paso corresponde a una o más de las [capacidades imprescindibles del MVP](./Alcance-del-MVP).

## Flujo principal

```
1. Definir objetivo    →   2. Planificar   →   3. Ejecutar y registrar
                                                     ↓
                          5. Adaptar el siguiente paso  ←   4. Analizar
```

### 1. Definir objetivo

El usuario define qué quiere conseguir. Ejemplo: mejorar la marca en 5 km y ganar fuerza.

Corresponde a: **Perfil y objetivos deportivos**.

### 2. Planificar

La IA propone un plan basado en las circunstancias del usuario (objetivos, disponibilidad, equipamiento, restricciones).

Corresponde a: **Planificador de carrera y fuerza**.

### 3. Ejecutar y registrar

El usuario anota qué hizo y cómo se sintió: duración, distancia, ritmo, pesos, repeticiones, percepción del esfuerzo.

Corresponde a: **Entrenamiento del día** + **Registro de resultados**.

### 4. Analizar

La aplicación compara el plan con los resultados reales.

Corresponde a: **Historial y análisis**.

### 5. Adaptar el siguiente paso

Se conserva o ajusta el plan, **explicando el motivo** del cambio.

Corresponde a: **Asistente que explica y adapta**.

El ciclo se repite con cada sesión.

---

## Decisión de diseño clave: el historial de cambios

La IA puede recomendar cambios, pero la aplicación debe **conservar un historial claro** de:

- Lo que estaba planeado.
- Lo que realmente ocurrió.
- Por qué se modificó el plan.

Esto permite revisar decisiones semanas después y evita que un cambio de rutina borre la lógica del entrenamiento original.

**Implicación**: nunca se debe sobrescribir un plan. Cada cambio se registra como un evento en el historial.

---

## Pendiente de definir

- *Por definir*: estructura concreta del modelo de datos para sesiones, planes y eventos de cambio.
- *Por definir*: formato y granularidad de las "explicaciones" que dará la IA al proponer un cambio.
- *Por definir*: comportamiento cuando la IA no está disponible (¿el motor de planificación puede seguir funcionando en modo degradado?).