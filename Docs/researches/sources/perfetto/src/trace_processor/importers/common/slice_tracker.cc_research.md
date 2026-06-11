# Research: sources/perfetto/src/trace_processor/importers/common/slice_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/slice_tracker.cc`
Implements the main synchronous slice stack engine for begin/end/scoped events. Important behaviors: names are translated before insert, `StartSlice` sets parent/depth and tracks per-track stacks, `CompleteSlice` matches pending slices by optional name/category, `MaybeCloseStack` repairs or rejects invalid overlap patterns while incrementing stats/import logs, and `FlushPendingSlices` preserves unfinished slices but flushes/translates deferred args. Dependencies include `SliceTranslationTable`, `ArgsTranslationTable`, `ImportLogsTracker`, and `StatsTracker`. Risks are stack-state complexity, pending-duration sentinel semantics, and reliance on post-trace flushing for translated args.
