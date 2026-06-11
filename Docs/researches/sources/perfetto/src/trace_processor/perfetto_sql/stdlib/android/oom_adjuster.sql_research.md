# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/oom_adjuster.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/oom_adjuster.sql`
Purpose: decodes OOM-adjuster scores into buckets and reconstructs score intervals with reason metadata from `system_server` slices. Key symbols: `android_oom_adj_score_to_bucket_name`, deprecated `android_oom_adj_score_to_detailed_bucket_name`, `_oom_adjuster_intervals`, `android_oom_adj_intervals`; dependencies are `slices.with_context` and `counters.intervals`. Integration role: this is the canonical Android OOM-score interval source used throughout memory, LMK, and startup analyses. Risks/study: reason attribution uses “latest `updateOomAdj_*` before counter ts” heuristics and depends on the presence of both the counter and system-server slices.
