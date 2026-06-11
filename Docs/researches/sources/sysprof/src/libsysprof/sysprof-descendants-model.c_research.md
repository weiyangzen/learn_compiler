# Research: sources/sysprof/src/libsysprof/sysprof-descendants-model.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-descendants-model.c`
- Purpose: builds a derived `GListModel` representing stacks below a selected symbol, reusing callgraph summaries but rebuilding a subtree rooted at that symbol.
- Important symbols/config: own arena allocator, synthetic `root` summary bound to the requested symbol, and trace filtering via `sysprof_callgraph_list_traceables_for_symbol()`; optionally re-inserts process/thread nodes depending on callgraph flags.
- Dependencies/integration: depends on document symbolization, callgraph summary hash, private symbol equality helpers, and frame wrapper construction.
- Risks/study notes: descendant traces are rebuilt from raw traceables rather than reusing existing callgraph nodes, so counts/categories can diverge if symbolization logic changes between constructions; stack depth is capped at 128 here, lower than the main callgraph builder’s 1024.
