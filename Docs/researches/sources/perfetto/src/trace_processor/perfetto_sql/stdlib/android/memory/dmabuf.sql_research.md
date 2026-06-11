# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/dmabuf.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/dmabuf.sql`
Purpose: attributes dmabuf allocations/releases to threads and processes, with optional binder-based reattribution from gralloc back to clients. Key symbols: `_raw_dmabuf_events`, `_gralloc_binders`, `_attributed_dmabufs`, `_alloc_source`, `android_dmabuf_allocs`, `android_memory_cumulative_dmabuf`. Integration role: turns raw `mem.dma_heap_change` counters and binder flows into per-thread/process dmabuf time series. Risks/study: attribution quality depends on binder tracing and vendor gralloc process-name patterns; `_alloc_source` uses temporal heuristics for frees and can misattribute when allocation history is incomplete.
