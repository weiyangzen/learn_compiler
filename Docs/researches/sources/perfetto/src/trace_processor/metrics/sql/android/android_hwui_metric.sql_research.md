# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_hwui_metric.sql

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_hwui_metric.sql`
Purpose: summarizes RenderThread/UI-thread HWUI behavior and memory counters per process.

Important symbols/configuration: views for process selection (`hwui_processes`), slice stats (`hwui_draw_frame`, `hwui_flush_commands`, `hwui_prepare_tree`, `hwui_gpu_completion`, `hwui_ui_record`, shader/cache stats), and process-level memory counters; final output is repeated `ProcessRenderInfo`.

Dependencies/integration: directly uses `sched`, `slice`, `thread`, `process`, thread/process counter tracks.

Risks: matching of UI thread name via `thread.name = substr(process.name, -15)` is heuristic; only processes with a `RenderThread` are considered.

Study notes: older-style direct SQL metric, mostly based on slice-name conventions.
