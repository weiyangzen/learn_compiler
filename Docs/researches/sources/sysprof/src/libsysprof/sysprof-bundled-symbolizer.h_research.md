# Research: sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer.h`
- Purpose: public type/constructor for the bundled symbolizer.
- Important symbols/config: `sysprof_bundled_symbolizer_new()` returns a `SysprofSymbolizer`.
- Dependencies/integration: public front door to the bundled-symbol path.
- Risks/study notes: behavior depends entirely on presence and correctness of document file `__symbols__`.
