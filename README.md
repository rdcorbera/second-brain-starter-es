# Second Brain

Base de conocimiento personal de trabajo, mantenida por agentes de IA — para **cualquier rol, en cualquier organización**. Formato: Open Knowledge Format (OKF v0.1) — markdown + frontmatter, portable y legible por humanos y agentes.

Tú aportas las fuentes (reuniones, documentos, lo que averiguas en el día) y haces las preguntas; los agentes clasifican, resumen, cruzan referencias, detectan contradicciones y mantienen todo al día. El sistema se **personaliza a tu rol** al correr `/setup`: ahí se crean tus áreas de conocimiento, tu mapa de personas y hasta tipos de documento propios de tu trabajo.

## Puesta en marcha

1. Abrir esta carpeta en VS Code con GitHub Copilot habilitado.
2. Verificar que los prompt files estén activos: setting `chat.promptFiles: true` (los skills viven en `.github/prompts/`).
3. Abrir Copilot Chat en modo Agent y correr `/setup`. La entrevista (6 rondas) personaliza el sistema a tu rol y genera tu contexto, áreas, GOALS.md y fichas iniciales.
4. Ritual diario: soltar todo en `00-inbox/` → `/procesar-inbox` → `/briefing-diario`.
5. Ritual semanal: `/actualizacion-semanal`.

La guía completa está en `GUIA-DE-USO.md` y las convenciones en `.github/copilot-instructions.md`.

## Recomendado: Obsidian como visor

Abre esta misma carpeta como bóveda de Obsidian, en paralelo a VS Code: Copilot escribe, tú navegas. El **graph view** muestra la forma del conocimiento (hubs, huérfanos, clusters por proyecto) y el plugin **Dataview** puede generar tablas dinámicas sobre el frontmatter OKF (preguntas abiertas por responsable, decisiones por estado, etc.). El **Web Clipper** de Obsidian sirve para capturar documentación web directo al inbox como markdown.

## Escala futura

El patrón índice-primero funciona bien hasta cientos de páginas. Si el brain crece más allá, considera un buscador local sobre markdown (ej. [qmd](https://github.com/tobi/qmd), con CLI y MCP server) para que los agentes busquen en vez de navegar índices.

## Uso con Claude Code

El sistema también está configurado para usarse directamente con [Claude Code](https://claude.com/claude-code), sin necesidad de VS Code ni Copilot. Las instrucciones equivalentes a `.github/copilot-instructions.md` se cargan automático desde `CLAUDE.md`, y los mismos skills están disponibles en `.claude/skills/` (`/setup`, `/procesar-inbox`, `/briefing-diario`, etc.), invocables igual con `/nombre` desde la terminal.
