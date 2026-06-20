---
name: insumos-hackaton
description: >-
  Diseña insumos para la "Hackatón de Invierno" de vibe coding dirigida a
  estudiantes de 1ro y 2do medio de Chile. Úsala cuando el usuario pida crear,
  diseñar o redactar materiales de la hackatón: el plan de capacitación de 2
  horas sobre vibe coding, la página web interactiva para aprender vibe coding,
  guiones para monitores, retos conectados a los ODS (Objetivos de Desarrollo
  Sostenible) u otros insumos formativos del evento. Garantiza coherencia de
  contexto, español chileno cercano para adolescentes y tono épico y motivador.
---

# Insumos para la Hackatón de Invierno (vibe coding)

Esta skill te ayuda a diseñar materiales de alta calidad para la **Hackatón de
Invierno**, un bootcamp de 6–8 horas para **estudiantes de 1ro y 2do medio de
Chile** (~14–16 años) que crean soluciones a los **ODS** usando **vibe coding**
(IA aplicada a la programación).

## Antes de empezar (siempre)

1. **Lee el contexto.** Abre y usa `references/contexto-hackaton.md` para conocer
   propósito, público, metodología y cronograma. No inventes datos del evento.
2. **Lee la guía de estilo.** Abre `references/guia-estilo.md` para el tono
   (español chileno, cercano, épico), principios pedagógicos para 14–16 años,
   identidad visual y reglas de uso responsable de IA con menores.
3. **Confirma parámetros faltantes.** Si el usuario no especifica algo clave
   (duración exacta, nombre del colegio, ODS objetivo, herramienta de IA a usar,
   nivel de los estudiantes), pregúntale antes de generar. No asumas en silencio.
4. **Parte de la plantilla** correspondiente al insumo y reemplaza los marcadores
   `{{...}}` y los bloques `<!-- TODO: ... -->` con contenido real.

## Catálogo de insumos

### 1. Plan de capacitación (2 horas) de vibe coding
- **Plantilla:** `templates/plan-capacitacion.md`.
- **Objetivo:** que un estudiante (o monitor) sin experiencia entienda qué es el
  vibe coding y construya algo pequeño y funcional guiado por IA en 2 horas.
- **Reglas:**
  - La agenda debe **sumar exactamente 2:00 h** en bloques con horario.
  - Estructura recomendada: gancho/bienvenida → ¿qué es vibe coding? → demo en
    vivo → práctica guiada → reto en equipo conectado a un **ODS** → cierre y
    próximos pasos.
  - Incluye **objetivos de aprendizaje** medibles, **dinámicas activas**
    (aprender-haciendo, no clase magistral), **evaluación formativa** breve,
    **checklist de materiales/licencias** y **tips para monitores**.
  - Lenguaje claro, ejemplos concretos y cercanos a la realidad chilena.

### 2. Página web interactiva para aprender vibe coding
- **Plantilla:** `templates/pagina-web.html`.
- **Formato:** **un único archivo HTML autocontenido** (HTML + CSS + JS
  embebidos). Sin paso de build. Solo se permiten CDNs opcionales si son
  imprescindibles; si los usas, deja que falle con elegancia sin conexión.
- **Debe incluir, sí o sí:**
  - **Hero épico animado** con gancho potente y llamado a la acción.
  - Sección **"¿Qué es vibe coding?"** explicada para adolescentes.
  - **Quiz / desafíos** interactivos con feedback inmediato y puntaje.
  - **Simulador de prompts**: el estudiante escribe un prompt y ve una respuesta
    de IA **simulada localmente** (sin llamar a ninguna API ni requerir claves).
  - **Animaciones y gamificación**: barra de progreso, insignias, microanimaciones.
  - **Conexión con los ODS**: cómo el vibe coding ayuda a resolver retos reales.
  - **Cierre / llamado a la acción** hacia la hackatón.
- **Calidad:** responsive (móvil primero), accesible (contraste, foco visible,
  respeta `prefers-reduced-motion`), sin errores de consola, carga rápida.
- **Estética "épica y alucinante":** dark mode, gradientes/neón, glassmorphism y
  microanimaciones (ver `references/guia-estilo.md`), pero sin sacrificar
  legibilidad ni accesibilidad.

### Otros insumos (mismo flujo)
Si piden guiones para monitores, fichas de retos por ODS, rúbricas de evaluación,
diplomas, formularios de diagnóstico, etc., reutiliza el **contexto** y la **guía
de estilo**, propón una estructura clara y confirma parámetros antes de generar.

## Reglas de calidad transversales
- **Español de Chile**, cercano y motivador; evita tecnicismos sin explicar y el
  lenguaje infantilizado. Hablas con adolescentes capaces, no con niños.
- **Aprender-haciendo:** prioriza retos cortos, ejemplos concretos y resultados
  visibles por sobre la teoría.
- **Uso responsable de IA:** menciona límites, verificación de lo que genera la
  IA, privacidad y seguridad de menores cuando corresponda.
- **Inclusión:** ejemplos diversos, sin estereotipos, accesibles para distintos
  niveles previos.
- Tras generar un insumo, **resume qué creaste y qué decisiones tomaste**, y
  ofrece próximos pasos (p. ej. adaptarlo a un colegio u ODS específico).
