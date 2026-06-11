# Research: sources/perfetto/src/trace_processor/trace_processor_context.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_processor_context.cc`
- Purpose: builds and clones `TraceProcessorContext` state across three scopes: global, per-machine, and per-trace/per-machine. It is the ownership/orchestration layer for trackers, parser-side helpers, descriptor pools, sorting, and forked contexts.
- Important symbols: `InitGlobalState`, `InitPerMachineState`, `InitPerTraceState`, `InitPerTraceAndMachineState`, `Copy*State`, `CreateSorter`, `TraceProcessorContext::ForkContextForTrace`, `DestroyParsingState`.
- Configuration behavior: `CreateSorter` maps `Config::parsing_mode` to `TraceSorter::EventHandling`, with a dev override via `dev_flags["drop-after-sort"] == "true"`.
- Dependencies: heavily couples to tracker classes (`ClockTracker`, `ProcessTracker`, `SliceTracker`, `FlowTracker`, etc.), `TraceStorage`, `TraceReaderRegistry`, `DescriptorPool`, `ClockSynchronizer`, and context pointer/forking utilities.
- Integration role: `TraceProcessorStorageImpl` and `TraceProcessorImpl` rely on this file to create the root parsing/query context and to fork isolated contexts per trace/machine while sharing selected state.
- Risks: manual split between init/copy buckets is fragile; adding a new context member requires touching multiple init/copy paths. `DestroyParsingState` preserves a small allowlist (`storage`, heap graph, clock converter, system info, descriptor pool) via manual moves, so lifecycle regressions are easy if new post-parse survivors are introduced.
