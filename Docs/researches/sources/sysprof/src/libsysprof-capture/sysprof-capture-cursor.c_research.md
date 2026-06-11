# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-cursor.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-cursor.c`
- Purpose: iterates capture frames through a reader and optional OR-list of conditions, invoking a callback for matches.
- Key symbols/config: `SysprofCaptureCursor` holds a copied reader, dynamic condition array, and a `reversed` bit; `foreach()` peeks frame type, dispatches to specific reader methods, skips unknown frames, then applies conditions.
- Dependencies/integration: built directly atop `SysprofCaptureReader` and `SysprofCaptureCondition`; callback signature controls early termination.
- Risks/study notes: `reversed` is toggled by `sysprof_capture_cursor_reverse()` but unused in visible iteration logic, suggesting incomplete or external behavior; adding conditions uses `_sysprof_reallocarray()` and aborts on ENOMEM via `assert`.
