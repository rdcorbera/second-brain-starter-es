---
mode: agent
description: 'Inicializa y personaliza el brain para cualquier rol: entrevista en 6 rondas que genera contexto, áreas, catálogo de tipos y GOALS.md.'
---

# Skill: Setup del Brain

Inicializar y **personalizar** la base de conocimiento para el rol de quien la instala. Este skill es el adaptador del sistema: lo que en otros brains está cableado, aquí se genera según las respuestas. Regla central: **no fabricar nada** — si una respuesta es delgada, la sección queda delgada; usar las palabras del usuario, no reescribirlas en tono corporativo.

## Fase 0 — Escanear

Revisar si `.github/copilot-instructions.md` ya tiene "Quién soy" completado y si existen proyectos en `/01-proyectos/`. Si hay contenido real, preguntar si quiere empezar de cero o construir sobre lo existente.

## Fase 1 — Entrevista (6 rondas)

Conversacional, una ronda a la vez. Al cerrar cada ronda, resumir brevemente lo capturado para que corrija antes de avanzar. Si una respuesta es vaga, sondear UNA vez y seguir.

**Ronda 1 — Quién eres.** Nombre, organización, rol exacto, hace cuánto, qué entregables produce tu trabajo, qué te energiza, idioma preferido para el contenido (default: español), contexto personal relevante.

**Ronda 2 — Tu proceso de trabajo.** ¿Cómo fluye tu trabajo de inicio a fin? ¿De quién recibes insumos y a quién entregas? ¿Tu planificación es trimestral, mensual, por sprints, continua? (esto define el "periodo" del sistema y el nombre de las carpetas de proyecto, ej. `2026-Q3-...` o `2026-08-...`).

**Ronda 3 — El mapa de personas.** Con qué roles y personas interactúas regularmente: nombre, rol, a quién reporta (si lo sabes), cómo trabaja. **Cada persona genera una ficha** con la plantilla `persona.md` en `/02-areas/personas/`.

**Ronda 4 — Tus áreas de conocimiento.** ¿Cuáles son tus responsabilidades continuas y dominios de conocimiento? (ej. para un vendedor: clientes, producto, competencia; para un abogado: contratos, regulación, litigios). Por cada área:
- Crear su carpeta en `/02-areas/` (kebab-case) con un `index.md` mínimo.
- Capturar los estándares, políticas o reglas que ya conoce como documentos `Lineamiento`.
- Preguntar si el rol necesita **tipos de documento propios** (ej. `Cliente`, `Experimento`, `Caso`). Si sí: agregarlos al catálogo en copilot-instructions.md y crear su plantilla en `/05-sistema/plantillas/` siguiendo el estilo de las existentes.
- Preguntar si `/03-recursos/` necesita carpetas adicionales (crear las acordadas).
Lo que no sepa NO se inventa: se anota como hueco a capturar con el uso.

**Ronda 5 — Reglas de comunicación.** Cómo quiere que los agentes le hablen (directo / con matices / balanceado), manías o reglas específicas, restricciones de confidencialidad propias de su organización (agregar a la regla de Confidencialidad), y cualquier cosa que los agentes NUNCA deban hacer.

**Ronda 6 — Objetivos del periodo (3 bloques).**
1. Proyectos/iniciativas asignadas activas (nombre + una línea cada una).
2. Objetivos personales del periodo (con métrica y fecha si es posible).
3. Objetivos de tu equipo o área que te tocan o quieres impulsar.
Empujar suavemente por especificidad: "certificación X antes de septiembre" vale 10 veces más que "aprender más".

## Fase 2 — Generar

1. Completar "Quién soy", "Mi rol y proceso", la regla de Confidencialidad y "Estado actual" en `.github/copilot-instructions.md` (en primera persona, con su voz). Si el periodo no es trimestral, ajustar las menciones a "trimestre" en los skills y en GOALS.md.
2. Completar `GOALS.md` con los 3 bloques.
3. Crear las carpetas de áreas y recursos acordadas, con sus `index.md`.
4. Crear las fichas de Personas y regenerar `/02-areas/personas/ORGANIGRAMA.md` (Mermaid `graph TD` desde los campos `reporta-a`; relaciones desconocidas = nodos con "¿reporta a?" y su Pregunta transversal).
5. Crear los Lineamientos capturados y las plantillas de tipos nuevos.
6. Por cada proyecto de la Ronda 6 que quiera arrancar ya, sugerir correr `/nueva-iniciativa` (no crearlos aquí).

## Fase 3 — Revisar y confirmar

Mostrar TODO lo generado antes de escribir. Iterar ediciones puntuales hasta que confirme. Solo entonces escribir archivos, actualizar `index.md` afectados y loguear en `/log.md`: `**Initialization**: Setup completado — N personas, N áreas, N lineamientos, GOALS.md.`
