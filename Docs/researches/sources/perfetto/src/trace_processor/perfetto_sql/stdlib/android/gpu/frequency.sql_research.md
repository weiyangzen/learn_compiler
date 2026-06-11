# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/frequency.sql

Source group: `group-007523-72911270a21b`
Grouped report: `Docs/researches/groups/group-007523-72911270a21b_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/gpu/frequency.sql`
Purpose: intervalizes GPU frequency counters and retains previous/next values. Important symbols: `android_gpu_frequency`, built via `counter_leading_intervals!` over `gpu_counter_track.name = 'gpufreq'`. Deps: `counters.intervals`, `gpu_counter_track`, `counter`. Integration role: standardized per-GPU frequency time series. Risks/study notes: depends on `gpu_id` being populated and on interval helper semantics for `delta_value`/`next_value`.
