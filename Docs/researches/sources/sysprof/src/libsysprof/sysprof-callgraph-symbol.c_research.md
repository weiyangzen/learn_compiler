# Research: sources/sysprof/src/libsysprof/sysprof-callgraph-symbol.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-callgraph-symbol.c`
- Purpose: implements public `SysprofCallgraphSymbol` wrappers and an internal `GListModel` that materializes them from a symbol array.
- Important symbols/config: wrapper exposes `symbol`, `callgraph`, and summary augment; list model lazily creates wrapper objects in `get_item()`.
- Dependencies/integration: depends on internal callgraph summary hash and symbol arrays built by `sysprof-callgraph.c`.
- Risks/study notes: `sysprof_callgraph_symbol_list_model_dispose()` chains to `sysprof_callgraph_symbol_parent_class`, which looks suspicious because this type’s parent is the list-model class, not `SysprofCallgraphSymbol`; worth auditing as a likely copy/paste bug.
