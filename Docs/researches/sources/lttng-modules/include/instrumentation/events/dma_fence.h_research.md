# Research: sources/lttng-modules/include/instrumentation/events/dma_fence.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/dma_fence.h`
- Purpose: Defines a compact trace family for DMA fence lifecycle and wait/signal events.
- Important symbols/configuration: Single reusable class `dma_fence_class` emits `driver`, `timeline`, `context`, and `seqno`, with instances for `emit`, `init`, `destroy`, `enable_signal`, `signaled`, `wait_start`, and `wait_end`.
- Dependencies/integration: Relies on `struct dma_fence` and its `ops` callbacks for human-readable names, so probe correctness depends on fence ops being populated and callable at trace time.
- Risks/study notes: Minimal version handling means low maintenance surface, but the trace reads through function pointers (`get_driver_name`, `get_timeline_name`), so study potential lifetime/nullability assumptions in fence implementations.
