# Research: sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_malformed_filter.json

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/Instrumentation/Instrumentor/test_malformed_filter.json`
Purpose: malformed-expression negative fixture. Important config uses `filter="atomicity_ordering >"` on a post-load hook. Dependencies/integration: parser diagnostic coverage. Risks/study notes: this isolates plain syntax failure without type complications.
