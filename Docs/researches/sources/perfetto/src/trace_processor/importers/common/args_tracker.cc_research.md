# Research: sources/perfetto/src/trace_processor/importers/common/args_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/args_tracker.cc`
Purpose: implements buffered arg collection and flush-to-storage behavior for per-row arg sets.

Important symbols/configuration:
- `AddArg` appends `GlobalArgsTracker::Arg` records with table pointer/column/row identity.
- `Flush` groups args first by key occurrence order, then by `(ptr, col, row)` to build stable arg sets before interning via `GlobalArgsTracker`.
- Writes resulting `ArgSetId` back into the destination dataframe column, branching on legacy nullability encoding.
- `ToCompactArgSet` extracts buffered args without flushing.
- `NeedsTranslation` scans buffered args against an `ArgsTranslationTable`.

Dependencies/integration:
- Relies on `GlobalArgsTracker` for canonical arg-table interning and deduplication.
- Tightly coupled to dataframe legacy nullability APIs and `TraceProcessorContext::global_args_tracker`.

Risks/study notes:
- Flush ordering is deliberate: duplicate-key semantics depend on same-key grouping preserving original relative order.
- `PERFETTO_FATAL` on unsupported nullability means schema evolution here must be coordinated.
- Destructor calls `Flush`, so object lifetime controls commit timing.
