# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/memory_breakdown.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/memory_breakdown.sql`
Purpose: intervalizes key per-process memory counters, clips them to process lifetime, subtracts a zygote baseline for selected tracks, and correlates them with OOM buckets. Key symbols: `android_process_memory_intervals`, `_memory_breakdown_oom_intervals_prepared`, `_memory_breakdown_mem_oom_span_join`, `android_process_memory_intervals_by_oom_bucket`; dependencies are `android.oom_adjuster` and `counters.intervals`. Integration role: this is the main generic Android process-memory time-series surface. Risks/study: zygote adjustment uses a coarse average baseline and only for selected tracks; spike detection is simple absolute delta > 100 MiB; process detection for zygote is explicitly TODO-level heuristic.
