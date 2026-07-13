# Second Brain — instrucciones para Claude Code

Este proyecto fue diseñado originalmente para GitHub Copilot Chat. Las instrucciones completas (quién soy, convenciones OKF, estructura del repositorio, reglas para agentes) viven en `.github/copilot-instructions.md` para que sigan siendo válidas también para quien use Copilot. Este archivo las importa para que Claude Code las cargue automáticamente en cada sesión.

@.github/copilot-instructions.md

## Nota para Claude Code

- Los skills (`/setup`, `/briefing-diario`, `/consultar`, etc.) están en `.claude/skills/`, no en `.github/prompts/` — son la adaptación de los prompts de Copilot al formato de Claude Code. El contenido es equivalente; si se edita un skill, conviene revisar si el `.prompt.md` correspondiente en `.github/prompts/` también debería actualizarse (y viceversa) para que ambas herramientas se mantengan en paridad.
- `/setup` sigue escribiendo su resultado en `.github/copilot-instructions.md` (no en este archivo) — es la fuente de verdad importada arriba.
