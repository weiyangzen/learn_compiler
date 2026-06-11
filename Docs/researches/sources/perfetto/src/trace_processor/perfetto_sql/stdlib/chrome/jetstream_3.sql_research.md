# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/jetstream_3.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/jetstream_3.sql`
Purpose: identifies JetStream 3 benchmark slices and computes per-subtest, per-benchmark, and overall scores. Important symbols: mapping view `_chrome_jetstream_3_benchmark_name`; function `chrome_jetstream_3_renderer_main_utid`; views `_chrome_jetstream_3_measure_slice`, `_chrome_jetstream_3_wsl_slice`, `_chrome_jetstream_3_subtest_score`, `_chrome_jetstream_3_leaf_benchmark_score`; table `chrome_jetstream_3_measure`, table `chrome_jetstream_3_benchmark_score`, and function `chrome_jetstream_3_score()`. Dependencies: `slice`, `thread_track`, category `blink.user_timing`; heavy use of `VALUES`, ranking, arithmetic/geometric means. Integration role: embeds JetStream 3 benchmark semantics directly in SQL for trace-based score derivation. Risks/study notes: benchmark-name mapping and `worst_case_count` are hardcoded; WSL is treated specially; scoring assumes durations are meaningful and positive.
