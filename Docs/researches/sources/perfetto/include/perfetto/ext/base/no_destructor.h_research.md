# Research: sources/perfetto/include/perfetto/ext/base/no_destructor.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/no_destructor.h`
Purpose: inline storage wrapper that constructs `T` once and intentionally never runs `T`’s destructor. Important symbols: template `NoDestructor<T>` and `ref()` accessors. Integration role: used for function-local statics or globals that must avoid static destruction order issues and heap allocation. Risk/study: leaking destruction is intentional, so this is only appropriate for process-lifetime objects.
