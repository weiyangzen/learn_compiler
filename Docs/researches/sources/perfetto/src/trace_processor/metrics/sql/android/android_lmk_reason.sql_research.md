# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_lmk_reason.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_lmk_reason.sql`
Purpose: reconstructs process/ION memory context around each LMK event.

Important symbols/configuration: includes LMK module and runs ION/process memory/process metadata metrics; builds time-point joins `oom_score_at_lmk_time`, `ion_at_lmk_time`, `lmk_process_sizes`, and `lmk_process_sizes_output`; emits repeated LMK entries with nested process lists.

Dependencies/integration: depends on `android_lmk_events`, `oom_score_span`, `ion_timeline`, `rss_and_swap_span`, and `process_metadata`.

Risks: interval joins use `BETWEEN ts AND ts + MAX(dur - 1, 0)` to avoid right-edge inclusivity issues; if spans are missing at LMK timestamps, context fields can disappear.

Study notes: one of the better examples of point-in-time reconstruction from span tables.
