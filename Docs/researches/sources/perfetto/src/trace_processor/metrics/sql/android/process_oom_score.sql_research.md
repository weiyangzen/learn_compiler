# Research: sources/perfetto/src/trace_processor/metrics/sql/android/process_oom_score.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/process_oom_score.sql`
Normalizes `oom_score_adj` process counters into time spans. The single output `oom_score_span` joins `counter` to `process_counter_track`, partitions by `track_id`, computes `dur` with `LEAD(..., trace_end() + 1)`, and exposes `oom_score_val` as `INT`. Integration role is base input for OOM-priority memory breakdowns and joins; study note: it only uses rows with non-null `upid`.
