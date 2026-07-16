# Guía de uso — Second Brain

Instructivo completo para instalar, configurar y operar la base de conocimiento. Sirve para cualquier rol en cualquier organización: el sistema se adapta a tu trabajo durante el `/setup`.

---

## 1. Qué es este sistema

Un **wiki personal mantenido por agentes de IA**. Tú aportas las fuentes (transcripciones, documentos, lo que averiguas en el día) y haces las preguntas; los agentes hacen el trabajo pesado: clasificar, resumir, cruzar referencias, detectar contradicciones, mantener índices y organigrama.

Combina cuatro patrones:

| Patrón | Qué aporta |
|---|---|
| **PARA** | Estructura temporal: proyectos (con fecha de fin), áreas (responsabilidades continuas), recursos, archivo |
| **OKF v0.1** | Formato verificable: markdown + frontmatter tipado, `index.md`, `log.md` |
| **LLM Wiki** | Filosofía: wiki compilado que se integra con cada ingesta, fuentes crudas inmutables |
| **Skills de Copilot** | Mecánica: comandos `/skill` que ejecutan flujos de entrevista y mantenimiento |

**Qué lo hace genérico:** nada de tu rol está cableado en los archivos. El `/setup` te entrevista y a partir de tus respuestas crea tus áreas de conocimiento, tu mapa de personas, tus lineamientos, tu ciclo de planificación (trimestral, mensual, sprints) e incluso tipos de documento propios de tu trabajo (ej. `Cliente` para un vendedor, `Caso` para un abogado, `Experimento` para un investigador).

---

## 2. Herramientas necesarias

### Obligatorias

| Herramienta | Para qué | Instalación |
|---|---|---|
| **Git** | Versionado del brain (historial, respaldo) | https://git-scm.com/downloads |
| **Visual Studio Code** | El entorno donde viven los agentes | https://code.visualstudio.com |
| **GitHub Copilot** (extensión) | Los agentes que operan el brain | Marketplace de VS Code: instalar `GitHub Copilot` y `GitHub Copilot Chat` |
| **Licencia de Copilot** | Acceso a los modelos (Claude Opus, Sonnet, Haiku) | La licencia de tu organización o una personal. **Verificar la política de uso de IA de tu organización antes de ingresar información interna** |
| **Python 3.10+** | Convertir los insumos binarios (PDF, Word, Excel, PowerPoint, draw.io) a markdown | Ver **Paso 2**. Ojo: **no viene garantizado en ninguna plataforma** — macOS trae 3.9, que se queda corto, y Windows no trae nada |

> **Sobre Python:** sin él, los agentes no pueden leer un `.pdf` ni un `.pptx`. Y si los leyeran
> directamente, quemarían miles de tokens y se abriría la puerta a que inventen. La conversión la
> hace un script determinista que cuesta cero tokens; el agente solo lee el markdown resultante.
> Si todo tu material es texto plano (transcripciones, notas), podés saltarte el Paso 2 e instalarlo
> el día que recibas el primer adjunto.

> **Nota:** el patrón funciona igual con otros agentes de código (Claude Code, Codex, etc.) — los skills son markdown y se adaptan con cambios menores. Esta guía asume GitHub Copilot.

### Recomendadas (opcionales)

| Herramienta | Para qué | Instalación |
|---|---|---|
| **Obsidian** | Visor del wiki: graph view, navegación por enlaces | https://obsidian.md |
| **Plugin Dataview** (Obsidian) | Tablas dinámicas sobre el frontmatter (preguntas por responsable, decisiones por estado) | Obsidian → Settings → Community plugins → "Dataview" |
| **Obsidian Web Clipper** | Capturar documentación web como markdown directo al inbox | https://obsidian.md/clipper |
| **Markdown Preview Mermaid Support** (VS Code) | Previsualizar los diagramas Mermaid | Marketplace: `bierner.markdown-mermaid` |

---

## 3. Instalación inicial (una sola vez)

### Paso 1 — Crear el repositorio

```bash
unzip second-brain-starter.zip
cd second-brain
git init
git add .
git commit -m "Inicialización del brain"
```

Recomendado: repositorio remoto **privado** como respaldo (verificar primero la política de tu organización sobre dónde puede alojarse esta información — puede corresponder el Git corporativo y no uno personal).

```bash
git remote add origin <url-del-repo-privado>
git push -u origin main
```

### Paso 2 — Instalar el conversor de insumos (Python)

Solo si vas a recibir adjuntos (PDF, Word, Excel, PowerPoint, draw.io, HTML). Si tu material
es todo texto, saltá al Paso 3 y volvé cuando haga falta.

**Antes que nada, comprobá la versión.** Hace falta **3.10+**:

```bash
python3 --version     # Windows: python --version
```

- **macOS** — el Python que trae el sistema es **3.9.6 y no sirve**. Instalar uno propio:
  `brew install python@3.13`
- **Windows** — no trae Python; el comando `python` es un stub que abre la Microsoft Store.
  Instalar desde [python.org](https://www.python.org/downloads/) o `winget install Python.Python.3.13`
- **Linux** — según la distro. En Debian/Ubuntu hace falta además el paquete del venv:
  `sudo apt install python3.12 python3.12-venv`

Después, crear el entorno e instalar las dependencias:

```bash
# macOS / Linux
python3 -m venv 05-sistema/scripts/.venv
05-sistema/scripts/.venv/bin/pip install -r 05-sistema/scripts/requirements.txt
```

```powershell
# Windows
python -m venv 05-sistema\scripts\.venv
05-sistema\scripts\.venv\Scripts\pip install -r 05-sistema\scripts\requirements.txt
```

Comprobar que quedó bien, con cualquier PDF a mano:

```bash
python3 05-sistema/scripts/a-markdown.py <un-archivo.pdf> --stdout
```

Debe imprimir markdown. Si algo falla, el script dice qué instalar — no hace falta adivinar.
El `.venv/` no se versiona (está en `.gitignore`): cada persona lo crea en su máquina.

> Funciona en macOS, Linux y Windows. Detalle de motores, límites y decisiones en
> `05-sistema/scripts/README.md`.

### Paso 3 — Abrir en VS Code y activar los prompt files

```bash
code .
```

Los skills viven en `.github/prompts/*.prompt.md`. Para que Copilot los detecte:

1. Settings (`Ctrl+,` / `Cmd+,`) → buscar `prompt files` → activar **Chat: Prompt Files**.

O en `settings.json`:

```json
{
  "chat.promptFiles": true
}
```

### Paso 4 — Verificar el modo Agent y los modelos

1. Abrir Copilot Chat (`Ctrl+Alt+I` / `Cmd+Alt+I`).
2. En el selector de modo, elegir **Agent**.
3. En el selector de modelo, verificar los modelos disponibles. Regla práctica:
   - **Haiku** → ingesta simple de inbox (barato, rápido)
   - **Sonnet** → el modelo por defecto del día a día
   - **Opus** → solo `/decision` y `/diagrama` (donde el razonamiento importa)
4. Escribir `/` en el chat: deben aparecer los skills. Si no, ver Solución de problemas.

### Paso 5 — Correr el setup (aquí el sistema se vuelve TUYO)

```
/setup
```

La entrevista tiene 6 rondas (~30 minutos): quién eres, cómo fluye tu trabajo y cuál es tu ciclo de planificación, tu mapa de personas, tus áreas de conocimiento (aquí se crean las carpetas y los tipos de documento propios de tu rol), reglas de comunicación y confidencialidad de tu organización, y objetivos del periodo (proyectos asignados + personales + de equipo).

**Nada se escribe sin que lo revises y confirmes.**

### Paso 6 — Crear tu primer proyecto

```
/nueva-iniciativa
```

Ten a mano la documentación que dispara el proyecto (brief, requerimientos, propuesta — lo que sea): suéltala en `00-inbox/` cuando el skill la pida. Además de la estructura, genera un análisis inicial con las dudas clasificadas por responsable — tu primera lista de preguntas.

### Paso 7 — (Opcional) Configurar Obsidian

1. Obsidian → **Open folder as vault** → seleccionar la carpeta del brain.
2. Instalar Dataview. Uso en paralelo: VS Code + Copilot escriben, Obsidian navega (graph view: `Ctrl+G`).

Ejemplo de consulta Dataview:

````markdown
```dataview
TABLE responsable, bloqueante, fecha-creacion
FROM "01-proyectos"
WHERE type = "Pregunta" AND estado != "respondida"
SORT bloqueante DESC, fecha-creacion ASC
```
````

---

## 4. Operación diaria

### El ritual de la mañana (~5-10 min)

```
1. Soltar en 00-inbox/ todo lo pendiente de ayer
   (transcripciones, documentos recibidos, notas sueltas)
2. /procesar-inbox      ← clasifica, integra, detecta contradicciones
3. /briefing-diario     ← repasa preguntas abiertas, registra lo averiguado
```

Convención de nombres en el inbox: `YYYY-MM-DD-descripcion-corta.ext`. No hace falta ser prolijo — el Bibliotecario clasifica; solo evita nombres como `notas3.txt`.

#### Qué formatos acepta el inbox

Texto plano, y estos adjuntos, que se convierten solos a markdown (requiere el Paso 2):

| Formato | Qué hay que saber |
|---|---|
| `.pdf` | Si está escaneado (sin capa de texto), avisa en vez de devolver vacío |
| `.docx` `.pptx` | En PowerPoint entran también **las notas del orador** |
| `.xlsx` | Se muestrean las primeras 50 filas por hoja, no se vuelca entera (una hoja de 1.500 filas son ~18.800 tokens de ruido; muestreada, ~830). El original completo queda en `raw/` y se consulta si hace falta |
| `.drawio` | Se convierte a un diagrama Mermaid legible |
| `.html` `.yaml` | Se limpia la plantilla web (`nav`, `footer`) antes de convertir |
| `.doc` `.ppt` `.xls` | **No se pueden leer** (binarios de antes de 2007). Abrilos en Office y «Guardar como» al formato moderno |

**Los «Avisos de conversión» importan.** Cuando la conversión pierde algo, el markdown lo dice
arriba de todo: un PDF sin capa de texto, una hoja truncada, un Excel con fórmulas sin calcular.
No los ignores ni los borres — son la diferencia entre saber que falta un dato y creer que no existe.

### Alrededor de cada reunión

```
ANTES:    /preparar-reunion     ← agenda: preguntas a hacer, pendientes a cobrar
DESPUÉS:  soltar transcripción o notas en 00-inbox/ → /procesar-inbox
```

Si la reunión produjo una decisión importante, el Bibliotecario lo detectará y propondrá `/decision` — o córrelo tú directamente.

### Al trabajar

```
/decision   ← registrar o deliberar una decisión (valida contra decisiones previas y lineamientos)
/diagrama   ← flujos, procesos, secuencias, organización
/consultar  ← preguntar cualquier cosa a la base ("¿qué decidimos sobre X y por qué?")
```

Cambiar a **Opus** para `/decision` y `/diagrama`.

### Commit diario

```bash
git add . && git commit -m "brain: $(date +%F)" && git push
```

Puedes pedirle al agente que lo haga al final de cada `/procesar-inbox`.

---

## 5. Rituales periódicos

| Frecuencia | Comando | Qué hace | Duración |
|---|---|---|---|
| **Semanal** (ej. viernes) | `/actualizacion-semanal` | Pulso, objetivos (3 bloques), estado por proyecto, pendientes vencidos | ~15 min |
| **Mensual** | `/curar` | Lint estructural (índices, enlaces, OKF) y de contenido (contradicciones, huérfanos, obsolescencia) | ~15 min revisando propuestas |
| **Por periodo** (según tu ciclo) | `/cierre-periodo` | Archiva proyectos extrayendo el conocimiento reutilizable, retro de objetivos, prepara GOALS.md | ~30-45 min |

---

## 6. Referencia rápida de comandos

| Comando | Cuándo usarlo | Modelo |
|---|---|---|
| `/setup` | Una sola vez, al inicio (o para rehacer el contexto) | Sonnet |
| `/nueva-iniciativa` | Nace un proyecto u objetivo con entidad propia | Sonnet |
| `/procesar-inbox` | Diario, o cada vez que haya material en `00-inbox/` | Haiku/Sonnet |
| `/briefing-diario` | Al iniciar el día | Sonnet |
| `/preparar-reunion` | Antes de reunirte con alguien | Sonnet |
| `/consultar` | Cualquier pregunta contra la base | Sonnet (Opus si es complejo) |
| `/decision` | Al tomar o deliberar una decisión importante | **Opus** |
| `/diagrama` | Al crear o actualizar diagramas | **Opus** |
| `/actualizacion-semanal` | Una vez por semana | Sonnet |
| `/curar` | Mensual o cuando algo se sienta desordenado | Sonnet |
| `/cierre-periodo` | Al cerrar tu ciclo de planificación | Sonnet |

---

## 7. Reglas de oro del operador

1. **Todo pasa por el inbox.** Si no está en el brain, no existe. La disciplina de soltar todo en `00-inbox/` es lo único que el sistema no puede hacer por ti.
2. **Nada se queda en el inbox más de un día.** El valor está en el conocimiento integrado, no en el material crudo acumulado.
3. **Los originales no se tocan.** `00-insumos/raw/` es inmutable; el wiki lo cita.
4. **Lo que no sabes es una Pregunta, no un supuesto.** Nunca dejes que un agente (ni tú) rellene un hueco con una suposición sin registrarla.
5. **Confidencialidad.** Nunca ingresar credenciales, secretos ni datos personales de clientes o terceros. Ante la duda, consulta la política de IA de tu organización — y registra sus restricciones en el /setup para que los agentes las respeten.
6. **Revisa antes de confirmar.** Los skills muestran los cambios antes de escribir — ese punto de control existe para usarse, especialmente las primeras semanas.
7. **Itera los prompts.** Los skills son markdown en `.github/prompts/`. Si un agente hace algo mal repetidamente, edita su prompt — es la forma de "entrenar" el sistema para tu rol.

---

## 8. Solución de problemas

**Los comandos `/skill` no aparecen en el chat.**
Verificar: (a) `chat.promptFiles: true`; (b) que abriste la carpeta del brain como workspace (no una carpeta padre); (c) versión reciente de VS Code y Copilot Chat. Si persiste, revisar la documentación vigente de "Copilot customization / prompt files" en https://code.visualstudio.com/docs.

**No aparecen los modelos deseados en el selector.**
Depende del plan de Copilot y de la configuración del administrador. En Copilot Business/Enterprise, el admin debe habilitar los modelos alternativos en las políticas de la organización.

**El agente no respeta las convenciones (frontmatter, tipos, logs).**
Verificar que `.github/copilot-instructions.md` existe y que el setting `github.copilot.chat.codeGeneration.useInstructionFiles` está activo. Si el problema es con un skill específico, reforzar la regla dentro de su `.prompt.md`.

**Los diagramas Mermaid no se ven.**
En VS Code, instalar `Markdown Preview Mermaid Support` y abrir con `Ctrl+Shift+V`. En Obsidian, Mermaid se renderiza nativo.

**`/procesar-inbox` clasifica mal un archivo.**
Procesarlo individualmente: mencionar el archivo en el chat e indicar a qué proyecto pertenece. Si el error es recurrente, agregar la regla de clasificación al prompt del skill.

**«a-markdown.py necesita Python 3.10+ y este es 3.9.x».**
Le pasa a todo el mundo en macOS: el Python del sistema es 3.9.6 y se queda corto. `brew install python@3.13`, borrar `05-sistema/scripts/.venv` y rehacer el Paso 2 con el intérprete nuevo.

**«Falta markitdown» aunque lo instalaste.**
El venv no está donde el script lo busca (`05-sistema/scripts/.venv`) o se creó con un Python
demasiado viejo. Borralo y rehacé el Paso 2. Sirve comprobar la versión del venv:
`05-sistema/scripts/.venv/bin/python --version` (Windows: `...\.venv\Scripts\python --version`).

**Un `.pdf` se convirtió casi vacío.**
Está escaneado: es una imagen, no texto. El markdown lo avisa. Opciones: pedir el original digital
a quien lo mandó, o pasarle un OCR antes. **No dejes que el agente "deduzca" el contenido** —
ahí es donde empiezan las invenciones.

**Un `.xlsx` salió con columnas vacías.**
Son fórmulas sin valor calculado en caché: pasa con libros generados por otro sistema y nunca
abiertos en Excel. El markdown lo avisa. Solución: abrir el libro en Excel/LibreOffice y guardarlo.

**Necesito más de 50 filas de una hoja.**
El muestreo es a propósito (una hoja entera son decenas de miles de tokens de ruido). Para un caso
puntual: `python3 05-sistema/scripts/a-markdown.py <archivo.xlsx> --filas 200 --stdout`. El original
íntegro siempre está en `raw/`.

**El brain creció y las consultas se sienten lentas o incompletas.**
El patrón índice-primero funciona hasta cientos de páginas. Más allá, instalar un buscador local de markdown como [qmd](https://github.com/tobi/qmd) (CLI + MCP server) y actualizar `/consultar` para usarlo.

---

## 9. Anatomía del repositorio (mapa mental)

```
second-brain/
├── .github/
│   ├── copilot-instructions.md   ← el "sistema operativo": convenciones, reglas, tu contexto
│   └── prompts/                  ← los 11 skills
├── GUIA-DE-USO.md                ← este documento
├── index.md · log.md             ← índice raíz y log global
├── GOALS.md                      ← objetivos del periodo (3 bloques)
├── PREGUNTAS-ABIERTAS.md         ← todas las dudas pendientes (autogenerado)
├── 00-inbox/                     ← la puerta de entrada de TODO
├── 01-proyectos/                 ← proyectos activos (insumos, reuniones, decisiones, preguntas)
├── 02-areas/                     ← lo permanente: tus áreas (creadas en /setup) + personas y organigrama
├── 03-recursos/                  ← sistemas y herramientas, glosario, y lo que tu rol necesite
├── 04-archivo/                   ← periodos cerrados (con sus retros)
└── 05-sistema/
    ├── plantillas/               ← una plantilla OKF por tipo de documento
    └── scripts/                  ← a-markdown.py: convierte los adjuntos a markdown (cero tokens)
```

Regla para ubicar cualquier cosa: **¿tiene fecha de fin?** → proyecto. **¿Es responsabilidad continua?** → área. **¿Es referencia?** → recurso. **¿Ya terminó?** → archivo.
