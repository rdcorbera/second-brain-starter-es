---
name: procesar-inbox
description: El Bibliotecario, modo ingesta: clasifica, integra al wiki y detecta contradicciones con lo ya sabido.
---

# Skill: Procesar Inbox

Procesar TODO lo que haya en `/00-inbox/` (excepto README.md). Principio rector: **integrar, no solo archivar** — una fuente nueva puede tocar muchas páginas existentes.

## 1. Clasificar

Determinar qué es cada archivo (transcripción, documento recibido, nota rápida, diagrama, correo) y a qué proyecto o área pertenece. Si es ambiguo, preguntar — nunca adivinar el proyecto.

## 2. Preservar el original (capa cruda inmutable)

Antes de transformar: mover el original a `00-insumos/raw/` del proyecto correspondiente (o `/03-recursos/raw/` si es transversal), con nombre `YYYY-MM-DD-descripcion.ext`. Los originales NUNCA se editan ni se borran — son la fuente de verdad que el wiki cita.

## 2.5 Normalizar a markdown (si el original es binario)

`.pptx .docx .xlsx .pdf .drawio .html .yaml` **no se abren ni se interpretan directamente** — se convierten:

```bash
python3 05-sistema/scripts/a-markdown.py <ruta-al-raw> --out <00-insumos/ del proyecto> --origen /<ruta-bundle-del-raw>
```

En Windows el intérprete se llama `python` (o `py`), no `python3`. El resto es idéntico: el script se re-ejecuta solo dentro de su venv en cualquier plataforma.

Deja un `.md` (`type: Insumo`; `type: Diagrama` si es `.drawio` → va a `03-diagramas/`) que cita al raw. **Leer ese `.md`, nunca el binario:** la conversión es determinista y cuesta cero tokens; leer el binario los quema y abre la puerta a inventar.

- Completar el `description: <pendiente>` que dejó el script — es el único campo que necesita criterio.
- Si trae **«Avisos de conversión»**, atenderlos, no borrarlos: dicen qué se perdió. Un PDF sin capa de texto o una hoja truncada que importe → decírselo al usuario o abrir una `Pregunta`; nunca rellenar el hueco a ojo.
- `.doc/.ppt/.xls` legacy: el script falla pidiendo «Guardar como» moderno. Reportarlo y dejar el archivo en el inbox.

El `.md` derivado es un insumo más: sigue al paso 3 y alimenta al wiki como cualquier otra fuente.

## 3. Transformar según tipo

**Transcripción de reunión** → nota `Reunion` (plantilla `reunion.md`) en `01-reuniones/`, nombre `YYYY-MM-DD-tema.md`, con Citation al raw. Extraer: resumen, decisiones, pendientes por persona, preguntas abiertas. Redactar autocontenido.

**Documento recibido u otro insumo** → raw + entrada descriptiva en el `index.md` del proyecto + dudas nuevas como Preguntas.

**Nota rápida / correo** → convertir al tipo OKF correspondiente o anexar a un documento existente.

## 4. Integrar al wiki (el paso que compone)

Por cada dato extraído, actualizar las páginas afectadas:
- Pendientes → tabla "Pendientes conmigo" de cada ficha `Persona`.
- Preguntas abiertas → documentos `Pregunta` en `05-preguntas/`. Si la fuente RESPONDE una pregunta existente, cerrarla (estado, respuesta, cita).
- Decisión relevante → proponer /decision (no crearlo solo).
- Conocimiento permanente (lineamiento, dato de sistema, relación de reporte) → actualizar Lineamiento / ficha Sistema / ficha Persona.

**Detección de contradicciones (obligatorio):** si algo de la fuente contradice una página existente (un lineamiento que cambió, un dato de sistema desactualizado, una decisión que ya no aplica), NO sobrescribir en silencio ni ignorar. Señalarlo al usuario: "La reunión dice X pero [página] dice Y — ¿cuál vale?". Al resolver, la página se actualiza dejando nota de supersesión: `> Hasta YYYY-MM-DD se creía X (fuente); superado por Y (fuente).`

## 5. Mantener el sistema

- Regenerar `PREGUNTAS-ABIERTAS.md` (bloqueantes primero, luego antigüedad; enlace + responsable + días abierta).
- Regenerar `/02-areas/personas/ORGANIGRAMA.md` si cambió alguna ficha Persona.
- Actualizar los `index.md` tocados. Loguear en el `log.md` de cada proyecto tocado y en `/log.md` global.
- El inbox queda vacío: todo procesado tiene su original en raw.

## 6. Reportar

Resumen final: N fuentes procesadas, páginas creadas/actualizadas, preguntas nuevas/cerradas, contradicciones encontradas y su resolución, y lo que requiere decisión del usuario.
