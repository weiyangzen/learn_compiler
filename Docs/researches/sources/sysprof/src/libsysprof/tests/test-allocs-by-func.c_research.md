# Research: sources/sysprof/src/libsysprof/tests/test-allocs-by-func.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-allocs-by-func.c`
- Analysis utility that builds a callgraph over allocation records and aggregates total allocated bytes per symbol.
- Important logic: custom `Augment { total_allocs }`, `augment_cb()` walks parent chain to accumulate sizes, and `callgraph_cb()` sorts summary symbols descending by aggregate bytes.
- Integration role: exercises async callgraph generation and symbol-backed summaries over allocation frames.
