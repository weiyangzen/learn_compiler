# Research: sources/perfetto/src/trace_processor/util/annotated_callsites.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/annotated_callsites.h`
- Purpose: interface and cached state for callsite annotation.
- Important symbols: `CallsiteAnnotation` enum, `AnnotatedCallsites`, internal `MapType` and FSM `State`, caches `map_types_` and `states_`.
- Dependencies/integration: header couples profiler tables/storage concepts with a context-backed classifier.
- Risks/study notes: annotation is path-dependent on parent callsites, not purely local to the current frame.
