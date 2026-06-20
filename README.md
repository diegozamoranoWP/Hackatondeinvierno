# Hackatón de Invierno 🧊🚀

Repositorio de materiales para la **Hackatón de Invierno**: un bootcamp de
vibe coding para **estudiantes de 1ro y 2do medio de Chile**, donde crean
soluciones a los **Objetivos de Desarrollo Sostenible (ODS)** con ayuda de la IA.

## Skill: `insumos-hackaton`

Este repo incluye una **skill de Claude Code** que ayuda a diseñar los insumos del
evento de forma coherente (contexto + español chileno + tono épico y motivador).

### Cómo usarla

Con Claude Code en este repositorio, invócala con:

```
/insumos-hackaton
```

…o simplemente pídele a Claude algo como:

- "Diseña el **plan de capacitación de 2 horas** de vibe coding."
- "Genera la **página web interactiva** para aprender vibe coding."
- "Crea fichas de retos por **ODS** para los equipos."

La skill leerá el contexto y la guía de estilo y partirá desde las plantillas.

### Qué contiene

```
.claude/skills/insumos-hackaton/
├── SKILL.md                          # punto de entrada e instrucciones
├── references/
│   ├── contexto-hackaton.md          # propósito, público, metodología, cronograma
│   └── guia-estilo.md                # voz, pedagogía, identidad visual y accesibilidad
└── templates/
    ├── plan-capacitacion.md          # plantilla del plan de 2 h (agenda = 120 min)
    └── pagina-web.html               # andamiaje HTML autocontenido (quiz, simulador,
                                       # animaciones/gamificación y ODS)
```

> La plantilla `pagina-web.html` es un único archivo autocontenido: ábrela en el
> navegador para verla funcionando con datos de ejemplo. La skill reemplaza los
> marcadores `{{...}}` y `<!-- TODO: ... -->` con el contenido real.
