# Research: sources/perfetto/src/trace_processor/importers/common/stack_profile_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/stack_profile_tracker.cc`
Implements canonical interning of callsites in `StackProfileCallsiteTable`. `InternCallsite` uses a unique-row hash map keyed by the full row `(depth, parent_id, frame_id)` and inserts only on first sight. Integration role is deduplicating callsite trees across profilers and JIT/V8 importers. Risk is limited to hash-map memory growth proportional to unique callsites.
