# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/utils.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank/utils.sql`
Purpose: defines helper functions used by scroll-jank metrics and long-task correlation. Important symbols: `_is_janky_frame`, `_jank_budget`, and `chrome_select_long_task_slices(name)`. Dependencies: `slice` and Chrome mojo arg keys like `chrome_mojo_event_info.*`. Integration role: utility layer for per-frame jank decision thresholds, required budget calculations, and extracting long-task IPC metadata. Risks/study notes: floating-point tolerances are explicitly encoded (`1e-9`); `chrome_select_long_task_slices` is category/name driven and only sees slices under `*scheduler.long_tasks*`.
