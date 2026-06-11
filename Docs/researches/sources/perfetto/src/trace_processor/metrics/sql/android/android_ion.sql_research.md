# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_ion.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_ion.sql`
Purpose: computes ION heap occupancy and allocation totals per heap.

Important symbols/configuration: `ion_timeline`, `ion_heap_stats`, `ion_raw_allocs`, `ion_alloc_stats`; parses heap names from `mem.ion` / `mem.ion_change` counter names; final output is repeated `AndroidIonMetric_Buffer`.

Dependencies/integration: based on counter and thread counter tracks.

Risks: special-cases `mem.ion` and `mem.ion_change` as heap `all`; positive-only allocation delta accounting mirrors allocation rather than net lifetime usage.

Study notes: very similar structure to FastRPC and DMA-heap metrics.
