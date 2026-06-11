# Research: sources/perfetto/test/trace_processor/diff_tests/parser/memory/tests.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/memory/tests.py`
Memory parser tests focused on CMA allocation slices and Android DMA buffer tracking. It uses synthetic `TextProto` ftrace packets and validates `slice` creation (`mm_cma_alloc`) plus `EXTRACT_ARG` enrichment from intermediate migrate-range info, and a `mem.dma_buffer` track with size-based naming. Dependencies are ftrace event parsers for `cma_alloc_start/info/finish`, `mm_alloc_contig_migrate_range_info`, and `dma_heap_stat`. Integration role is ensuring kernel memory events become coherent counters/slices rather than raw-only records. Risk centers on pairing start/finish events and unit formatting (`1 kB`) assumptions.
