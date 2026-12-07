# CLAUDE.md

Guía para asistentes de IA (Claude Code y otros) que trabajen en este repo. Escribe en español.

## Documentación obligatoria (se refleja en el vault de Obsidian)

Al terminar **cualquier** trabajo en este repo (feature, fix, refactor, docs, infra), antes de abrir
o cerrar la PR:

1. **`CHANGELOG.md`**: añade una línea por cambio bajo la sección del día `## AAAA-MM-DD`
   (créala arriba del todo si no existe; la más nueva primero). Una línea = qué cambió, en
   lenguaje claro, con el número de PR si lo hay.
2. **Nota en `docs/cambios/`**: crea `docs/cambios/AAAA-MM-DD-tema-corto.md` (o actualiza la del
   mismo tema) con este formato:

   ```markdown
   # Título corto del cambio

   **Qué se hizo:** …
   **Por qué:** …
   **Pendiente:** … (o «nada»)
   ```

3. **Descripción de la PR** con la plantilla de `.github/pull_request_template.md`:
   *Qué cambia / Por qué / Pendiente / Notas para el vault*.

Escribe todo en español. No pongas secretos, claves ni datos personales de clientes o pacientes.
Cada mañana una tarea lee `CHANGELOG.md` y `docs/cambios/` (solo lectura) y actualiza la nota de
este proyecto en el vault de Obsidian de david-zequeira.
