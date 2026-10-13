# Identidad visual y dirección de arte

> Brand system v1.0 · Octubre 2026

La dirección de Itera es **editorial, humana y precisa**, con la energía justa para motivar a entrenar sin convertir la aplicación en un espectáculo visual. No debe parecer una app de gimnasio llena de números, una red social deportiva ni un videojuego de logros. Debe sentirse como una herramienta personal bien diseñada: entiende los objetivos, muestra lo importante y deja al usuario concentrarse en entrenar.

Referencias implícitas: el contexto deportivo y el valor del progreso (tipo Strava) más la lección de Femmto: las funciones deben ser fáciles de descubrir, pero no tienen que estar todas visibles al mismo tiempo.

---

## 1. Concepto creativo: progreso en movimiento

**Idea central**: cada sesión cuenta. Itera representa la mejora continua: no necesitas hacer todo perfecto hoy; necesitas entender dónde estás y cuál es el siguiente paso.

Tres adjetivos sostienen toda la dirección visual:

- **Humana**: acompaña sin juzgar, celebrar artificialmente ni presionar.
- **Editorial**: jerarquías tipográficas fuertes, números protagonistas y espacio para respirar.
- **Precisa**: cada dato, botón y gráfico tiene una función clara.

**El territorio visual**: una revista deportiva contemporánea con una herramienta de análisis personal.

- Los titulares tienen carácter y personalidad.
- Los números importantes son grandes, pero los secundarios no compiten por atención.
- El verde lima aparece en momentos significativos, no en cada elemento.
- Las tarjetas y los controles son discretos.
- Las gráficas explican tendencias en lugar de decorar.
- Las pantallas de entrenamiento eliminan todo lo que pueda distraer.

Principio unificador: una interfaz tranquila que sabe cuándo destacar algo.

---

## 2. Sistema de color

Paleta que combina un verde lima energético con tonos neutros ligeramente cálidos. Evita tanto la frialdad de una herramienta técnica como la agresividad de una marca deportiva convencional.

### Colores principales

| Token | Hex | Uso |
|-------|-----|-----|
| **Itera Lime** | `#C8F169` | Acción y progreso: botón principal, selección activa, hitos, progreso destacado |
| **Ink** | `#20231F` | Contraste y estructura: titulares, texto principal, botones oscuros en tema claro |
| **Canvas** | `#F7F7F2` | Fondo claro principal: superficie suave que deja respirar al contenido |
| **Surface** | `#E9EAE3` | Superficie secundaria: contenedores, divisores suaves, zonas de apoyo |

### Tema oscuro

| Token | Hex | Uso |
|-------|-----|-----|
| **Background** | `#171A17` | Fondo principal del tema oscuro |
| **Surface oscuro** | `#242824` | Tarjetas y superficies elevadas en tema oscuro |

> En el tema oscuro, el verde lima conserva su identidad y los fondos pasan a grafito. No invertir los colores de forma automática sin revisar cada componente.

### Reglas de uso del color

- El verde lima se reserva principalmente para acciones primarias, estados activos y progreso relevante.
- Los botones lima llevan texto **oscuro**, no blanco, para mantener buena legibilidad.
- Los fondos principales utilizan tonos neutros.
- El rojo se reserva para errores o situaciones que realmente lo requieren.
- El éxito no necesita ser verde lima en todas partes; puede expresarse con texto, iconografía y un estado claramente identificado.
- Las gráficas pueden usar varios tonos neutros y un color de acento. Solo añaden colores adicionales cuando una segunda serie de datos realmente los necesita.

**Importante**: el lima no debe ser el único indicador de estado. Los controles también necesitan texto, iconos o formas que permitan entenderlos sin depender exclusivamente del color.

---

## 3. Tipografía: carácter editorial, lectura sencilla

Combinación de una tipografía expresiva para titulares con otra excelente para interfaz y datos.

| Familia | Uso |
|---------|-----|
| **Space Grotesk** | Titulares, objetivos, nombres de secciones, cifras protagonistas. Geométrica, contemporánea, con personalidad editorial sin ser ornamental. |
| **DM Sans** | Botones, etiquetas, descripciones, ejercicios, mensajes de la IA. Amable, limpia y muy legible. |

Ambas disponibles en Google Fonts, lo que facilita su uso en Android y web.

**Datos numéricos**: cifras tabulares siempre que estén disponibles, para que los números no cambien de ancho en estadísticas y temporizadores.

### Escala tipográfica inicial

| Elemento | Tamaño de referencia | Peso |
|----------|---------------------|------|
| Titular principal | 32-40 px | Semibold |
| Título de pantalla | 26-30 px | Semibold |
| Título de sección | 19-22 px | Semibold |
| Nombre del ejercicio | 24-28 px | Semibold |
| Texto normal | 15-16 px | Regular |
| Etiquetas | 12-14 px | Medium |
| Cifra deportiva destacada | 36-48 px | Bold |

Los tamaños se adaptarán a las dimensiones del dispositivo y a la accesibilidad del sistema.

**Conflicto a resolver**: una tipografía editorial puede verse fantástica en una portada y resultar cansada en una pantalla de entrenamiento. Solución: reservar la expresividad para titulares y mantener la lectura funcional en el resto de la interfaz.

---

## 4. Logotipo: el ciclo que avanza

Sin siluetas de corredor, mancuernas ni rayos: son símbolos demasiado genéricos y limitarían la identidad a determinadas disciplinas.

Símbolo abstracto basado en tres ideas:

- **Iteración**: una trayectoria que vuelve a comenzar.
- **Progreso**: la trayectoria cambia o avanza en cada vuelta.
- **Continuidad**: el recorrido permanece abierto, sugiriendo que siempre hay un siguiente paso.

**Tagline de marca**: *"Progreso, vuelta a vuelta."*

### Reglas del logo

1. El símbolo debe funcionar por sí solo como icono de la app.
2. El logotipo principal utilizará `itera` en minúsculas, con una tipografía cuidadosamente ajustada.
3. Se diseñarán versiones a color, monocromática y negativa.
4. Sin sombras, degradados ni efectos tridimensionales.
5. El símbolo debe conservar su legibilidad en tamaños de 16, 24 y 48 px.
6. La versión pequeña tendrá prioridad sobre los detalles decorativos.

La flecha representa avance pero no debe dominar el símbolo. Si el resultado termina pareciendo un icono genérico de sincronización, convendrá explorar una forma más distintiva basada en el ritmo o la repetición.

---

## 5. Lenguaje de componentes UI

Donde la identidad se convierte en experiencia real. Todos los elementos deben comportarse de manera consistente.

### Botón principal

- Altura: 52-56 px.
- Esquinas: 12-14 px.
- Texto oscuro sobre fondo lima.
- Una sola acción primaria por pantalla.

### Tarjeta de sesión

- Fondo limpio, explicación breve, metadatos secundarios.
- La tarjeta invita a entrar; no intenta mostrar todo el entrenamiento.

### Métrica destacada

- Un dato protagonista.
- Un contexto útil.
- No una colección de cifras compitiendo por atención.

### Design tokens iniciales

| Token | Valor |
|-------|-------|
| Espaciado base | 4 px |
| Espaciado habitual entre elementos | 12-16 px |
| Padding de tarjetas | 16-20 px |
| Radio de tarjetas | 16 px |
| Radio de botones | 12-14 px |
| Altura de botones principales | 52-56 px |
| Borde de tarjetas | 1 px neutro |
| Elevación | Mínima; priorizar superficies y bordes |
| Transiciones | 150-220 ms, sin animaciones obligatorias |

El sistema debe contemplar estados de carga, error, deshabilitado, selección, foco y accesibilidad. Los elementos interactivos deben tener áreas táctiles cómodas, preferiblemente de al menos 44-48 px.

---

## 6. La pantalla más importante: entrenar sin distracciones

Decisión de UX más importante del proyecto.

Durante un ejercicio, Itera no debe seguir mostrando el calendario semanal, las gráficas, el chat de IA ni las estadísticas de carrera. En ese momento solo necesitas saber qué ejercicio toca y qué registrar.

**Dos modos de experiencia**:

- **Modo planificación**: explorar el plan, consultar estadísticas y conversar con la IA.
- **Modo entrenamiento**: interfaz simplificada, concentrada en el ejercicio actual.

### Reglas del modo entrenamiento

1. Un ejercicio ocupa el centro de la pantalla.
2. Los datos para ejecutar la serie son visibles sin abrir menús.
3. Registrar una serie es una acción principal, con resultado inmediato.
4. Modificar peso o repeticiones requiere pocos toques.
5. Las acciones secundarias (consultar técnica, añadir nota, informar de molestias) aparecen cuando son relevantes.
6. Al terminar, Itera confirma el resultado y presenta la siguiente serie o ejercicio.

Para carrera se aplica el mismo principio: objetivo, tiempo o distancia, intensidad y registro. No hace falta que ambas disciplinas tengan una interfaz idéntica; sí que compartan la misma lógica de simplicidad.

---

## 7. Propuesta para la pantalla principal

La pantalla de inicio debe contestar tres preguntas, en este orden:

1. ¿Qué me toca hoy?
2. ¿Qué necesito saber para hacerlo?
3. ¿Cómo voy progresando?

No debe intentar contestar todas las preguntas posibles en la misma pantalla.

### Jerarquía

- **Primero**: el entrenamiento recomendado, con un botón inequívoco para empezar.
- **Segundo**: la semana, para entender cómo encaja la sesión en el plan.
- **Tercero**: una pequeña muestra del progreso.
- **Navegación**: tres destinos principales, Hoy, Plan y Progreso. El perfil y los ajustes, accesibles desde un menú secundario.

La conversación con la IA no necesita ocupar un espacio fijo en la pantalla principal. Puede estar disponible mediante una acción contextual, por ejemplo: *"¿Por qué me toca esta sesión?"* o *"Necesito cambiar mi entrenamiento de hoy"*.

Así se evita que la IA se convierta en otro panel más que compite con el entrenamiento.

---

## 8. Datos y gráficas: analítica sin ruido

Las gráficas deben ser precisas cuando se necesita analizar, y la aplicación debe saber resumir cuando solo se quiere entender la evolución.

### Reglas para visualizaciones

- Una gráfica debe responder una pregunta concreta.
- Los títulos explican el hallazgo cuando puede determinarse con rigor.
- Las escalas y unidades siempre son visibles.
- Los cambios relevantes se explican con texto, no solo con colores.
- Los gráficos detallados se muestran bajo demanda.
- No comparar métricas incompatibles ni interpretar una sola sesión como una tendencia consolidada.

La pantalla de progreso puede tener más información que la de inicio, pero seguirá organizada por objetivos y disciplinas, no como un tablero con veinte indicadores simultáneos.

---

## 9. Ilustración y fotografía

Tres recursos, cada uno con una función definida:

- **Ilustraciones funcionales**: para explicar posiciones, movimientos y técnicas. Líneas simples, pocos detalles, fondo neutro. Nunca como decoración habitual.
- **Fotografía deportiva selectiva**: para bienvenida, objetivos, contenido educativo o momentos donde una imagen humana aporte contexto. No hace falta una fotografía en cada pantalla.
- **Gráficos abstractos**: para el lenguaje de marca, iconografía especial y pequeños elementos editoriales. Repeticiones, trayectorias y formas que sugieran iteración.

**No incorporar**: personajes animados, medallas tridimensionales, explosiones de partículas ni ilustraciones infantiles. La motivación debe surgir del progreso real y de una interfaz que ayuda, no de recompensas visuales constantes.

---

## 10. Conflictos de diseño y cómo resolverlos

| Tensión | Decisión de diseño |
|---------|--------------------|
| Editorial frente a legibilidad | Titulares expresivos, controles y textos funcionales sobrios. |
| Verde lima frente a elegancia | Usarlo como acento estratégico, no como fondo general. |
| Mucha información deportiva frente a simplicidad | Mostrar primero el resumen y revelar el detalle cuando se solicita. |
| IA adaptable frente a interfaz predecible | La IA puede cambiar el plan, pero no reorganizar arbitrariamente la interfaz ni ocultar acciones esenciales. |
| Personalización frente a simplicidad | Ofrecer muchas opciones, pero no presentarlas todas durante la configuración inicial. Las preferencias avanzadas disponibles cuando hagan falta, sin convertir el primer uso en un formulario interminable. |

---

## 11. La identidad visual resumida

> *Identidad editorial · Deporte · Progreso*

**Paleta**: Itera Lime, Ink, Canvas, Surface, más grafito para tema oscuro.

**Sistema tipográfico**:

- **Space Grotesk** — titulares y personalidad editorial.
- **DM Sans** — interfaz, controles y lectura.

**Principios de experiencia**:

- Una acción principal.
- Espacio en blanco.
- Progreso explicable.
- Modo entrenamiento.
- Tema adaptativo.
- Detalles bajo demanda.

---

## 12. Cómo llevarlo a la aplicación

Orden recomendado para implementar la identidad:

1. **Design tokens**: colores semánticos, tipografías, espaciado, radios, bordes y estados para los temas claro y oscuro.
2. **Componentes base**: botones, campos, tarjetas, métricas, etiquetas, controles de series y navegación.
3. **Tres pantallas prioritarias**: Hoy, Plan y el modo de entrenamiento.
4. **Pruebas de uso**: comprobar que se puede comenzar una sesión y registrar una serie sin buscar botones ni navegar por menús innecesarios.
5. **Progreso y gráficas**: incorporar después los componentes analíticos siguiendo las mismas reglas.
6. **Identidad final**: refinar el símbolo y generar las variantes necesarias para Android, web y materiales de marca.

**Recomendación**: no diseñar todas las pantallas de Itera de una sola vez. Primero hay que perfeccionar la experiencia de entrenamiento, porque es ahí donde la idea aporta su mayor valor.

La prueba definitiva de la identidad: si estás en mitad de una serie de bíceps, cansado y con el teléfono en una mano, Itera debe ayudarte a completar el entrenamiento, no pedirte que aprendas a usar la aplicación.

---

## Pendiente de definir

- *Por definir*: detalles finales del símbolo/logotipo (geometría concreta y variantes).
- *Por definir*: métricas accesibles adicionales (contrastes mínimos verificados WCAG).
- *Por definir*: icono adaptativo para Android (foreground + background separados).
- *Por definir*: guía oficial de microcopy (botones, confirmaciones, avisos de seguridad).