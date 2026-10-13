# Implementación de la identidad visual

> Resumen ejecutivo de cómo llevar la [identidad visual](./Identidad-visual) al producto.

Esta página es un atajo. Para detalles, convenciones, paletas, tipografías y componentes, consulta [Identidad-visual](./Identidad-visual).

## Orden recomendado

1. **Design tokens**: colores semánticos, tipografías, espaciado, radios, bordes y estados para los temas claro y oscuro.
2. **Componentes base**: botones, campos, tarjetas, métricas, etiquetas, controles de series y navegación.
3. **Tres pantallas prioritarias**: Hoy, Plan y el modo de entrenamiento.
4. **Pruebas de uso**: comprobar que se puede comenzar una sesión y registrar una serie sin buscar botones ni navegar por menús innecesarios.
5. **Progreso y gráficas**: incorporar después los componentes analíticos siguiendo las mismas reglas.
6. **Identidad final**: refinar el símbolo y generar las variantes necesarias para Android, web y materiales de marca.

## Filosofía de implementación

- No diseñar todas las pantallas de una sola vez. Primero perfeccionar la experiencia de entrenamiento, porque es ahí donde el producto aporta su mayor valor.
- La prueba definitiva: en mitad de una serie, cansado y con el teléfono en una mano, Itera debe ayudar a completar el entrenamiento, no pedir que se aprenda a usar la aplicación.

## Reglas duras que aplicar desde el inicio

- **Una acción primaria por pantalla** (botón principal en lima con texto oscuro).
- **El verde lima nunca es el único indicador de estado**; añadir texto, icono o forma.
- **El rojo se reserva para errores reales**.
- **Las gráficas no comparan métricas incompatibles ni interpretan una sola sesión como tendencia**.
- **Áreas táctiles mínimas de 44-48 px** en todo lo interactivo.
- **Estados contemplados**: carga, error, deshabilitado, selección, foco y accesibilidad.

---

## Pendiente de definir

- *Por definir*: stack técnico concreto (ver [Arquitectura-conceptual](./Arquitectura-conceptual)). Necesario antes de elegir si los tokens se implementan en Compose, CSS variables, JSON, etc.
- *Por definir*: herramienta de diseño (Figma, Penpot, etc.) para mantener una fuente única de verdad.
- *Por definir*: criterios formales de accesibilidad visual (contrastes verificados, tamaño mínimo de texto).