---
name: actualizacion-semanal
description: Actualización semanal: pulso, objetivos (3 bloques), estado de cada proyecto y pendientes vencidos.
---

# Skill: Actualización Semanal

## Fase 1 — Escanear antes de preguntar

Leer: "Estado actual" de copilot-instructions.md, `GOALS.md`, el `CONTEXT.md` de cada proyecto en `/01-proyectos/`, `PREGUNTAS-ABIERTAS.md`, y los pendientes de las fichas Persona. El objetivo: preguntar solo por lo que pudo cambiar, no hacer repetir todo.

## Fase 2 — Pulso semanal

Mostrar lo que decía la semana pasada y preguntar: ¿qué está funcionando?, ¿qué no?, ¿qué estás postergando o debes decidir?, ¿hacia qué te sientes jalado?, ¿deadlines próximos? ("igual" = mantener lo anterior).

## Fase 3 — Objetivos (los 3 bloques de GOALS.md)

Por bloque (iniciativas / personales / área): ¿algún avance, número nuevo o cambio de plan? Tight: si nada cambió, seguir. No hacer re-justificar objetivos existentes.

## Fase 4 — Proyectos

Por cada proyecto activo: mostrar su Estado actual y preguntar "¿Qué cambió en [X] esta semana?" ("sin cambios" = siguiente). Una pregunta por proyecto, máximo un follow-up.

## Fase 5 — Higiene

- Listar pendientes de terceros vencidos (>7 días): "¿sigue vivo, lo escalas o lo sueltas?"
- Listar preguntas abiertas >14 días sin avances: ¿siguen importando? Las muertas pasan a `estado: respondida` con nota "ya no relevante".
- Si el inbox tiene material sin procesar, avisar y ofrecer correr /procesar-inbox primero.

## Fase 6 — Escribir

Mostrar resumen de todos los cambios ANTES de editar. Luego: "Estado actual" en copilot-instructions.md (con fecha), `GOALS.md` (solo lo que cambió), sección "Estado actual" del CONTEXT.md de cada proyecto que cambió, `PREGUNTAS-ABIERTAS.md`, y logs (`/log.md` global + `log.md` de proyectos tocados). **Nunca reestructurar** un CONTEXT.md durante la semanal: solo estado y progreso.
