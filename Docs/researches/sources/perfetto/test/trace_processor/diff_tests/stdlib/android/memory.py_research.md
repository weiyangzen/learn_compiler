# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/memory.py

Source group: `group-007567-7f3c6b260b49`
Grouped report: `Docs/researches/groups/group-007567-7f3c6b260b49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/memory.py`
Purpose: diff-test suite for Android memory stdlib modules.

- `AndroidMemory(TestSuite)` exercises `android.memory.lmk`, `android.memory.process`, and `android.memory.dmabuf`.
- LMK tests synthesize `oom_score_adj_update` plus atrace `print` records such as `B|...|lmk,...`, `N|...|lowmemorykiller|...`, and `C|...|kill_one_process|...` to verify `android_lmk_events` timestamp selection, PID/process lookup, OOM score capture, and `kill_reason` derivation.
- `test_memory_oom_score_with_rss_and_swap_per_process` uses a real trace to validate the joined OOM-adjustment/memory view `memory_oom_score_with_rss_and_swap_per_process`, including rss/swap denormalized columns.
- DMA-BUF tests synthesize `dma_heap_stat` and some binder traffic. `android_dmabuf_allocs` checks raw alloc/free attribution; `android_memory_cumulative_dmabuf` checks cumulative per-thread/process accounting over time.
- Dependencies: Perfetto diff-test harness types (`DataPath`, `TextProto`, `Csv`, `DiffTestBlueprint`, `TestSuite`) and stdlib SQL modules loaded with `INCLUDE PERFETTO MODULE ...`.
- Integration role: guards parser behavior across legacy and current LMK encodings, and validates cross-table joins for memory attribution modules.
- Risks: many expectations depend on exact parser heuristics for binder-assisted attribution and legacy atrace strings; these tests are brittle to legitimate schema/name changes.
- Study note: the LMK cases are a useful map of supported Android low-memory event encodings.
