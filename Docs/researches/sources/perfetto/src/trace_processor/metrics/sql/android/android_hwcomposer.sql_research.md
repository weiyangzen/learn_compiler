# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_hwcomposer.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_hwcomposer.sql`
Purpose: aggregates HWComposer layer composition, execution-validation stats, and DPU vote counters globally and per display.

Important symbols/configuration: repeatedly runs `composition_layers.sql` for several track names plus `composer_execution.sql`; builds `display_ids`, `metrics_per_display`, `dpu_vote_metrics`; outputs `AndroidHwcomposerMetrics`.

Dependencies/integration: depends on helper metrics’ output tables, process-counter span helpers for DPU votes, and process table joins.

Risks: many track-name string constants encode vendor/platform conventions; DPU vote logic assumes dedicated kernel threads so `pid == tid`.

Study notes: multi-stage orchestration metric with extensive metric reuse via `RUN_METRIC`.
