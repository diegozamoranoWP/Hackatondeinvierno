# Guía de estilo — voz, pedagogía e identidad visual

Aplica esta guía a **todos** los insumos de la hackatón.

## 1. Voz y tono (texto)
- **Idioma:** español de **Chile**. Cercano, directo y motivador.
- **Trato:** habla de **"tú"** a estudiantes. Energía alta, sin ser cursi.
- **Adolescentes, no niños:** evita el lenguaje infantilizado. Son capaces; trátalos
  como creadores.
- **Claridad sobre jerga:** si usas un término técnico (prompt, IA, modelo, deploy),
  explícalo la primera vez con una analogía simple.
- **Épico pero honesto:** motiva ("vas a construir algo real hoy") sin prometer magia.
  Deja claro que la IA se equivoca y hay que revisarla.
- **Frases cortas.** Verbos de acción. Ejemplos concretos y chilenos (micro, feria,
  cancha, junta de vecinos, río, colegio) por sobre abstracciones.
- **Modismos con medida:** un toque local suma; saturar resta. Nada de groserías.

## 2. Principios pedagógicos (14–16 años, nivel inicial)
- **Aprender-haciendo:** que toquen, escriban y vean resultados en los primeros
  minutos. Minimiza la teoría pasiva.
- **Victoria temprana:** que logren algo funcional muy pronto para enganchar.
- **Retos cortos y escalonados:** del más simple al más ambicioso; cada paso visible.
- **Errores = parte del proceso:** normaliza fallar y reintentar; así funciona el
  vibe coding (iterar prompts).
- **Significado:** conecta cada actividad con un **ODS** o un problema real del barrio
  o colegio.
- **Colaboración:** equipos de 3; roles rotativos (quien escribe, quien prueba, quien
  presenta).
- **Inclusión:** ejemplos diversos y sin estereotipos; no asumas conocimientos previos.

## 3. Uso responsable de IA (con menores)
- La IA **puede equivocarse o inventar**: hay que **verificar** lo que entrega.
- **No compartir datos personales** ni de terceros en los prompts.
- Reconocer que se usó IA; la idea y el criterio son del equipo.
- Respeto: nada de generar contenido ofensivo, falso dañino o que vulnere a otros.

## 4. Identidad visual (para la página web y materiales gráficos)
Objetivo: **épico y alucinante**, pero legible y accesible.

- **Modo oscuro** como base. Fondo casi negro/azul profundo.
- **Paleta sugerida** (ajustable):
  - Fondo: `#0a0a14` / `#0d1117`.
  - Acentos neón: cian `#22d3ee`, violeta `#a855f7`, magenta `#ec4899`,
    verde `#22c55e` (para "ODS"/éxito).
  - Texto: `#e5e7eb` sobre fondo oscuro (contraste AA mínimo).
- **Gradientes** vivos en hero, botones e insignias; **glassmorphism** (paneles
  translúcidos con blur) para tarjetas.
- **Tipografía:** sans-serif del sistema (`system-ui`, `Segoe UI`, `Roboto`) o una
  fuente display vía CDN para titulares; cuerpo siempre muy legible.
- **Microanimaciones:** aparición al hacer scroll, hover con glow, contadores y
  barras de progreso animadas. Suaves, nunca mareantes.
- **Gamificación:** barra de progreso global, **insignias** que se desbloquean,
  puntaje en el quiz, mensajes de celebración.
- **Iconografía:** emojis o SVG simples; evita dependencias pesadas.

## 5. Accesibilidad (obligatoria)
- Contraste suficiente (WCAG AA) incluso con neón: usa neón en acentos, no en texto
  largo.
- **Foco visible** en elementos interactivos; navegable con teclado.
- Respeta **`prefers-reduced-motion`**: reduce o desactiva animaciones.
- Textos alternativos en imágenes/iconos informativos.
- Tamaños de toque cómodos en móvil (mínimo ~44px).
