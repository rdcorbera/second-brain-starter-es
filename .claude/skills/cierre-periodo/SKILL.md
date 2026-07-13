---
name: cierre-periodo
description: Cierra el periodo de planificación: archiva proyectos terminados extrayendo el conocimiento reutilizable, y hace el retro de objetivos.
---

# Skill: Cierre de Periodo

El "periodo" es el ciclo de planificación definido en copilot-instructions.md (trimestre, mes, ciclo — lo que /setup haya configurado).

## 1. Inventario

Listar proyectos de `/01-proyectos/` y preguntar por cada uno: ¿entregado, continúa el próximo periodo, o se cancela?

## 2. Extraer antes de archivar (el paso crítico)

Por cada proyecto que se archiva (entregado o cancelado), ANTES de moverlo:
- **Decisiones** — verificar que cada decisión relevante esté referenciada desde las fichas de Sistema afectadas (el archivo no debe esconder decisiones vivas).
- **Conocimiento permanente** — recorrer reuniones y preguntas respondidas buscando lineamientos, datos de sistemas o procesos que merezcan vivir en `/02-areas/` o `/03-recursos/`. Proponer promociones.
- **Lecciones** — preguntar: ¿qué funcionó y qué no en este proyecto? Crear `retro.md` (type: Playbook) dentro del proyecto.
- **Preguntas abiertas** — las que siguen importando se mueven a otro proyecto o a transversales; el resto se cierra con nota.

## 3. Archivar

Mover cada proyecto cerrado a `/04-archivo/<periodo>/`. Actualizar: `index.md` de proyectos y archivo, "Estado actual" de copilot-instructions.md, `PREGUNTAS-ABIERTAS.md`, logs.

## 4. Retro de objetivos

Recorrer los 3 bloques de `GOALS.md`: qué se logró, qué no y por qué (breve, sin juicio). Guardar el retro en `/04-archivo/<periodo>/retro-periodo.md` y dejar `GOALS.md` listo para los objetivos nuevos (mini-entrevista tipo Ronda 6 del /setup).

## 5. Log

Entrada en `/log.md`: proyectos archivados, promociones hechas, objetivos cumplidos.
