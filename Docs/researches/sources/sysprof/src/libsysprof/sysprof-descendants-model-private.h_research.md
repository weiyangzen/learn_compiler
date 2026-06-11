# Research: sources/sysprof/src/libsysprof/sysprof-descendants-model-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-descendants-model-private.h`
- Purpose: private constructor for a symbol-rooted descendants view over callgraph traces.
- Important symbols/config: `_sysprof_descendants_model_new(callgraph, symbol)`.
- Dependencies/integration: implemented in terms of `SysprofCallgraph` and `SysprofSymbol`.
- Risks/study notes: view semantics are internal and derived, not independently owned data.
