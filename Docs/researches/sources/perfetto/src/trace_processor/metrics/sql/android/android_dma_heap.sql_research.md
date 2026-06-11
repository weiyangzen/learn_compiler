# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_dma_heap.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_dma_heap.sql`
Purpose: summarizes DMA-BUF heap size evolution and per-process allocation deltas.

Important symbols/configuration: includes `android.memory.dmabuf`; `dma_heap_timeline`, `dma_heap_stats`, `_process_stats`; output reports avg/min/max size, total alloc size, total delta, and per-process deltas.

Dependencies/integration: uses `mem.dma_heap` counters plus `android_dmabuf_allocs`.

Risks: “delta” sums can be negative or netted; average is duration-weighted from counter spans.

Study notes: concise counter-plus-allocation metric.
