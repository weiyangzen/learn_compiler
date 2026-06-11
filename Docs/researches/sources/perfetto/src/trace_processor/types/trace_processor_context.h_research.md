# Research: sources/perfetto/src/trace_processor/types/trace_processor_context.h

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/trace_processor_context.h`
- Purpose: central ownership/state graph for trace processing, partitioned into global, per-trace, per-machine, and per-trace-and-machine resources.
- Important symbols: `TraceProcessorContext`, pointer aliases built on `TraceProcessorContextPtr`, `CreateRootContext`, `DestroyParsingState`, forking methods, nested `ForkedContextState`, and many tracker/storage members.
- Dependencies/integration: forward-declares most of trace processor internals; uses generated table IDs, `Destructible`, and `trace_processor_context_ptr.h` to support mixed ownership and build-time type elision.
- Risks/study notes: comments admit some state is miscategorized; many members are stored as `Destructible` placeholders, so correctness depends on external typed `GetOrCreate` patterns and careful lifetime/fork semantics.
