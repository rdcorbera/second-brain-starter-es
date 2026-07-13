---
mode: agent
description: 'El Bibliotecario, modo lint: salud estructural Y de contenido del wiki — índices, enlaces, contradicciones, huérfanos, obsolescencia.'
---

# Skill: Curar

Mantenimiento a demanda (recomendado: mensual). Correr las verificaciones y presentar un informe con propuestas — **no aplicar cambios masivos sin confirmación**.

## Lint estructural

1. **Conformidad OKF** — todo `.md` de conocimiento (excepto index/log/README y `raw/`) tiene frontmatter parseable con `type` del catálogo.
2. **Índices** — cada directorio con contenido tiene `index.md` actualizado (cada concepto con su `description`).
3. **Enlaces** — inventariar rotos. Distinguir: (a) conocimiento aún no escrito (válido en OKF — dejar, pero listar) vs (b) rutas mal escritas o archivos movidos (corregir).
4. **Organigrama** — regenerar desde las fichas; verificar que cada hueco de `reporta-a` tenga su Pregunta.
5. **Preguntas** — regenerar `PREGUNTAS-ABIERTAS.md`; detectar respondidas en el cuerpo pero con `estado: abierta`.
6. **Inbox** — material >2 días sin procesar.

## Lint de contenido (salud del conocimiento)

7. **Contradicciones entre páginas** — afirmaciones incompatibles entre fichas, lineamientos y ADRs. Listarlas con ambas fuentes; el usuario resuelve; dejar nota de supersesión en la superada.
8. **Obsolescencia** — afirmaciones con `timestamp` viejo que fuentes más recientes superaron, y lineamientos `en-revision` estancados.
9. **Páginas huérfanas** — documentos sin ningún enlace entrante (ni desde índices de contenido). Proponer: enlazarlas donde corresponda, o archivarlas si ya no aportan.
10. **Conceptos sin página** — sistemas, personas o términos mencionados repetidamente en reuniones/decisiones que no tienen su ficha propia. Proponer crearlas (mínimas, con TODOs).
11. **Conocimiento atrapado** — datos permanentes que viven solo en notas de Reunion y deben promoverse a Lineamiento/Sistema/Persona.
12. **Duplicados** — documentos que hablan de lo mismo; proponer fusión conservando Citations.
13. **Huecos investigables** — sugerir 3-5 preguntas nuevas que el estado del wiki hace evidentes (dependencias sin dueño, decisiones sin registro, áreas sin lineamientos).

## Cierre

Aplicar solo lo confirmado. Loguear en `/log.md`: `**Update**: Curaduría — hallazgos y acciones aplicadas.`
