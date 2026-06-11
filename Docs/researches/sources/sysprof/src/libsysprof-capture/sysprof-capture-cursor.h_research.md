# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture-cursor.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture-cursor.h`
- Purpose: public API for cursor-based capture traversal.
- Key symbols/config: defines `SysprofCaptureCursorCallback`, constructors/refcount ops, `foreach`, `reset`, `reverse`, `add_condition`, and reader access.
- Dependencies/integration: pairs with the condition API to provide a high-level frame iteration layer over capture files.
- Risks/study notes: callback comment correctly states `%TRUE` continues and `%FALSE` stops; callers should not expect random access, only sequential filtered traversal.
