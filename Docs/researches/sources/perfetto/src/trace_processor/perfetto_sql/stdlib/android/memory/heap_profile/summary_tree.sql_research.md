# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_profile/summary_tree.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_profile/summary_tree.sql`
Purpose: builds a full-callstack summary tree for native heap profiling samples. Key symbols: `_android_heap_profile_raw_callstacks`, `_android_heap_profile_cumulatives`, `android_heap_profile_summary_tree`; dependencies are `callstacks.stack_profile` and `graphs.scan`. Integration role: exports self/cumulative retained and total allocation sizes collapsed across all processes. Risks/study: the module intentionally merges all processes into one tree, so per-process interpretation needs extra filtering upstream.
