# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_profile/callstacks.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_profile/callstacks.sql`
Purpose: parameterizes callstack summarization for an arbitrary allocation table. Key symbols: macro `_android_heap_profile_callstacks_for_allocations`; dependency is `callstacks.stack_profile`. Integration role: reusable adapter that maps allocation metrics onto stack-profile callsite trees with self and alloc counters. Risks/study: caller must supply an allocation subquery with `callsite_id`, `size`, `count`, `alloc_size`, and `alloc_count`.
