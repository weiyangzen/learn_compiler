# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/memory/tests.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/memory/tests.py`
Purpose: broad memory metric suite covering ION, DMA heap, fastrpc, Android memory, LMK, CMA, and DMA-buffer tracks/counters. Important symbols: metrics `android_ion`, `android_dma_heap`, `android_fastrpc`, `android_mem`, `android_lmk`, `android_lmk_reason`; direct SQL over `slice`, `thread_counter_track`, `args`; many inline `TextProto` fixtures. Dependencies/integration: centralizes parser+metric coverage for memory tables and output protos. Risks/study notes: several tests assert raw storage artifacts (`mem.dma_buffer` track names, `inode` args), so schema drift in intermediate tables will break them even if high-level metrics remain correct.
