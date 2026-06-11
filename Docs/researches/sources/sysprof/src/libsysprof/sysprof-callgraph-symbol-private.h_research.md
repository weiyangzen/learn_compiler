# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-symbol-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-symbol-private.h`
- Purpose: private factory for a symbol-oriented `GListModel` over callgraph summaries.
- Important symbols/config: `_sysprof_callgraph_symbol_list_model_new()`.
- Dependencies/integration: used by `sysprof_callgraph_list_symbols()` and `list_callers()`.
- Risks/study notes: model depends on stable `GPtrArray` ownership from the callgraph internals.
