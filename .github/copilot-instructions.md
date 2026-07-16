# Second Brain — Instrucciones para agentes

Este repositorio es la base de conocimiento personal de trabajo de una persona en su organización. Su propósito: documentar todo lo que ocurre (reuniones, decisiones, documentos, personas, aprendizajes) y recuperarlo rápido para trabajar mejor y decidir con contexto completo.

Todo agente que trabaje en este repositorio debe leer este archivo completo antes de actuar. Este archivo se personaliza al correr `/setup`.

## Quién soy

<!-- TODO: se completa al correr /setup — nombre, rol, organización, estilo de comunicación preferido -->

## Mi rol y proceso

<!-- TODO: se completa al correr /setup — qué hago, qué entregables produzco, con qué roles/personas interactúo y para qué -->

## Principios (patrón LLM Wiki)

Este brain no es un archivo de notas: es un **wiki compilado que se integra con cada ingesta**.

1. **Integrar, no solo archivar.** Al ingerir una fuente nueva, actualizar todas las páginas afectadas (fichas, lineamientos, organigrama), no solo crear la nota. Una reunión puede tocar 10 documentos.
2. **Señalar contradicciones.** Si información nueva contradice una página existente, nunca dejar que convivan en silencio: señalarlo al usuario, y al resolverse, la versión superada queda anotada como tal (con fecha y fuente), no borrada.
3. **Fuentes crudas inmutables.** Los originales (transcripciones, documentos recibidos) se conservan siempre en `00-insumos/raw/` del proyecto. El wiki los cita; jamás los edita ni los reemplaza.
4. **Las respuestas valiosas se archivan.** Una síntesis, comparación o análisis generado al consultar la base no muere en el chat: se ofrece archivarlo como página para que las exploraciones compongan igual que las fuentes.

## Convenciones: Open Knowledge Format (OKF v0.1)

Este repositorio es un bundle OKF. Reglas obligatorias:

1. **Frontmatter tipado.** Todo archivo `.md` de conocimiento (excepto `index.md` y `log.md`) lleva frontmatter YAML con `type` obligatorio. Campos recomendados: `title`, `description` (una sola oración), `tags`, `timestamp` (ISO 8601).
2. **Catálogo de tipos** (usar exactamente estos valores):
   - `Iniciativa` — el CONTEXT.md de cada proyecto u objetivo con entidad propia.
   - `Insumo` — documento recibido convertido a markdown, con puntero a su original crudo. Lo genera `a-markdown.py`; no se redacta a mano.
   - `Reunion` — nota procesada de una reunión.
   - `Decision` — registro de una decisión con su contexto, alternativas y consecuencias (inspirado en los ADR).
   - `Pregunta` — duda abierta con estado y responsable.
   - `Persona` — ficha de una persona de la organización.
   - `Sistema` — ficha de un sistema, herramienta, producto o proceso de la organización.
   - `Lineamiento` — estándar, política o regla de trabajo vigente.
   - `Diagrama` — diagrama en Mermaid/PlantUML con su contexto (flujos, procesos, organización, etc.).
   - `Playbook` — proceso reutilizable paso a paso, o un análisis/síntesis archivado.
   - `Glosario` — término, sigla o jerga interna de la organización.

   `/setup` puede extender el catálogo con tipos propios del rol (ej. `Cliente`, `Experimento`, `Campania`). Todo tipo nuevo se documenta aquí y recibe su plantilla en `/05-sistema/plantillas/`.
3. **`index.md` por directorio** — lista de enlaces con la descripción de cada concepto, para divulgación progresiva. Sin frontmatter (excepto el de la raíz, que declara `okf_version: "0.1"`).
4. **`log.md` por alcance** — historia de cambios agrupada por fecha (`## YYYY-MM-DD`), más reciente primero. Existe uno global en la raíz y uno por proyecto. **Regla: quien escribe, loguea.** Todo skill que cree o modifique archivos termina agregando su entrada al log del alcance correspondiente.
5. **Enlaces bundle-relativos** — empezar con `/` (ej. `[Ana García](/02-areas/personas/ana-garcia.md)`). Los enlaces rotos se toleran: representan conocimiento aún no escrito.
6. **Citations** — cuando un documento afirma algo con fuente, listar las fuentes al final bajo `# Citations`, numeradas.

Las plantillas de cada tipo están en `/05-sistema/plantillas/`. Usarlas siempre.

## Reglas para los agentes

- **Idioma: español** por defecto (configurable en /setup). Todo el contenido se escribe en el idioma configurado.
- **Nunca fabricar.** Si falta información, se crea un documento `Pregunta` — jamás se inventa una respuesta ni se rellena con supuestos.
- **Nombres de archivo:** kebab-case, descriptivos y autocontenidos. Reuniones: `YYYY-MM-DD-tema-corto.md`. Decisiones: `dec-NNN-tema-corto.md`.
- **Diagramas siempre como texto** (Mermaid preferido, PlantUML aceptado) dentro de markdown. Nunca solo imágenes.
- **Mostrar antes de escribir.** Ante cambios masivos o edición de documentos existentes fuera del alcance del skill en ejecución, mostrar un resumen y pedir confirmación.
- **No repetir preguntas al usuario** cuya respuesta ya está en la base — buscar primero.
- **Confidencialidad:** nunca almacenar credenciales, secretos, tokens ni datos personales de clientes o terceros. Respetar la política de uso de IA de la organización; ante la duda, el dato sensible no entra. <!-- TODO: /setup agrega aquí las restricciones específicas de la organización -->

## Estructura del repositorio

```
second-brain/
├── .github/
│   ├── copilot-instructions.md   ← este archivo
│   └── prompts/                  ← skills invocables con /nombre
├── index.md                      ← índice raíz del bundle
├── log.md                        ← log global (semántico, no técnico)
├── GOALS.md                      ← objetivos del periodo (3 bloques)
├── PREGUNTAS-ABIERTAS.md         ← índice global de preguntas (autogenerado)
├── 00-inbox/                     ← todo lo crudo: transcripciones, docs recibidos
├── 01-proyectos/                 ← una carpeta por proyecto u objetivo activo
│   └── <YYYY-QN-nombre>/
│       ├── CONTEXT.md            ← qué es, estado, personas (type: Iniciativa)
│       ├── index.md / log.md
│       ├── 00-insumos/           ← documentación recibida (+ raw/ inmutable)
│       ├── 01-reuniones/         ← notas procesadas (type: Reunion)
│       ├── 02-decisiones/        ← registros de decisión (type: Decision)
│       ├── 03-diagramas/         ← flujos, procesos, secuencias (si aplica)
│       ├── 04-entregables/       ← el producto del proyecto
│       └── 05-preguntas/         ← dudas abiertas del proyecto (type: Pregunta)
│       (subcarpetas adaptables por proyecto vía /nueva-iniciativa)
├── 02-areas/                     ← conocimiento permanente por responsabilidad
│   ├── <una carpeta por área — las crea /setup según el rol>
│   └── personas/                 ← fichas + ORGANIGRAMA.md (autogenerado)
├── 03-recursos/
│   ├── sistemas-y-herramientas/  ← ficha por sistema/herramienta/producto (type: Sistema)
│   ├── glosario/                 ← jerga y siglas internas (type: Glosario)
│   ├── raw/                      ← fuentes crudas transversales
│   └── <más carpetas según el rol — las crea /setup>
├── 04-archivo/                   ← proyectos cerrados, por periodo
└── 05-sistema/
    ├── plantillas/               ← plantilla por cada tipo OKF
    └── scripts/                  ← utilidades deterministas (a-markdown.py: insumos → markdown)
```

## Insumos binarios

El inbox recibe `.pptx`, `.docx`, `.xlsx`, `.pdf`, `.drawio`, `.html` y `.yaml`. **Ningún agente
abre un binario ni lo interpreta**: lo convierte con `05-sistema/scripts/a-markdown.py` y lee el
`.md` resultante. La conversión es determinista y cuesta cero tokens; leer el binario los quema y
abre la puerta a inventar. Si el `.md` trae una sección «Avisos de conversión», se atiende: dice
qué se perdió. Detalle de motores y límites en `05-sistema/scripts/README.md`.

## Skills disponibles

| Skill | Cuándo | Modelo sugerido |
|---|---|---|
| `/setup` | Inicialización y personalización del brain (una vez) | Sonnet |
| `/nueva-iniciativa` | Nace un proyecto u objetivo con entidad propia | Sonnet |
| `/procesar-inbox` | Diario — clasificar y estructurar lo que hay en `00-inbox/` | Haiku/Sonnet |
| `/preparar-reunion` | Antes de reunirte con alguien | Sonnet |
| `/briefing-diario` | Al iniciar el día — repasar preguntas abiertas | Sonnet |
| `/consultar` | Preguntar a la base; síntesis con citas, archivable | Sonnet (Opus si es complejo) |
| `/decision` | Registrar o deliberar una decisión importante | Opus |
| `/diagrama` | Generar/actualizar diagramas (flujos, procesos, secuencias) | Opus |
| `/actualizacion-semanal` | Una vez por semana | Sonnet |
| `/curar` | Mantenimiento a demanda (índices, enlaces, duplicados) | Sonnet |
| `/cierre-periodo` | Al cerrar el trimestre/ciclo de planificación | Sonnet |

## Estado actual

> **Última actualización:** _(pendiente — correr /setup)_

<!-- TODO: /setup completa esta sección con el pulso semanal y los proyectos activos -->
