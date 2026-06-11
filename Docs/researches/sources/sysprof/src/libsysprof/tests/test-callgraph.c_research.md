# Research: sources/sysprof/src/libsysprof/tests/test-callgraph.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-callgraph.c`
- CLI for generating and optionally summarizing callgraphs from sample frames, with optional external kallsyms input and thread inclusion.
- Important symbols/configuration: `SYSPROF_CALLGRAPH_FLAGS_INCLUDE_THREADS`, `SYSPROF_CALLGRAPH_FLAGS_CATEGORIZE_FRAMES`, composite symbolizer stack (kallsyms + ELF + jitmap), and per-node `Augment { total }`.
- Study note: demonstrates canonical document-loader/symbolizer/callgraph flow and category-summary APIs.
