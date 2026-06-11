# Research: sources/perfetto/src/trace_processor/sorter/trace_sorter.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/trace_sorter.h`
Purpose: full sorter API and most template logic for typed streams/sinks and event staging.

Important symbols/configuration: `SortingMode` (`kDefault`, `kFullSort`) and `EventHandling` (`kSortAndPush`, `kSortAndDrop`, `kDrop`). `TimestampedEvent` stores timestamp plus packed allocator location and JSON marker; `SlowOperatorLess` adds JSON phase/duration tie-breaking. `Queue::Append` tracks monotonic suffix boundaries using `sort_start_idx_`/`sort_min_ts_`. `Stream<T>::Push` handles negative timestamp dropping, JSON slow-sort enablement, token-buffer appends, and max-ts tracking. `NotifyFlushEvent`/`NotifyReadBufferEvent` implement windowed extraction policy.

Dependencies/integration: central glue between tokenizers and parser sinks. Uses parser types like `JsonEvent`, `TracePacketData`, `FtraceData`.

Risks/study notes: several invariants are enforced with static assertions and `PERFETTO_CHECK/DCHECK`; negative timestamps are silently dropped with stats; slow sorting is triggered globally once an `X` JSON event is seen.
