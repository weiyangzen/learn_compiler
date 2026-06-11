# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_pointer_null_config.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_filter_pointer_null_config.json`
Purpose: positive pointer-null filtering fixture. Important config applies `filter="pointer!=null"` to both load and store post-hooks, with only pointer and ID enabled. Dependencies/integration: tests pointer-aware filter semantics and null literal handling. Risks/study notes: lean config makes null comparison behavior the sole topic.
