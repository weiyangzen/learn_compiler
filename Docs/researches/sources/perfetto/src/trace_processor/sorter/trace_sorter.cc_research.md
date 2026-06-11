# Research: sources/perfetto/src/trace_processor/sorter/trace_sorter.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/trace_sorter.cc`
Purpose: core event sorting/extraction engine for trace ingestion, including incremental extraction windows.

Important symbols/configuration: constructor captures storage/stats trackers and sorting/event handling modes. `SetSortingMode` only allows one-way transition from default to stricter mode before any event extraction. `Queue::Sort` re-sorts only the suffix known to be potentially unordered. `SortAndExtractEventsUntilAllocId` performs multi-queue merge extraction bounded by alloc ID and second-smallest queue timestamp, updates out-of-order stats, and either pushes or drops events based on `EventHandling`. Destructor discards any leftover buffered events through sinks.

Dependencies/integration: consumes `TraceTokenBuffer`, queue-local sinks, `GlobalStatsTracker`, and `TraceProcessorContext`.

Risks/study notes: incremental extraction logic assumes bursty per-queue ordering and optimizes for that rather than using a heap; out-of-order post-extraction events are dropped and only counted in stats; `token_buffer_.FreeMemory()` is opportunistic after extractions.
