# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/graphics_pipeline.sql

Source group: `group-007525-a63922059b53`
Grouped report: `Docs/researches/groups/group-007525-a63922059b53_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/graphics_pipeline.sql`
Purpose: normalizes `Graphics.Pipeline` trace slices into pre-aggregation surface-frame steps, post-aggregation display-frame steps, and linkage tables between inputs and frames. Important symbols: `chrome_graphics_pipeline_surface_frame_steps`, `chrome_graphics_pipeline_display_frame_steps`, `chrome_surface_frame_id_to_first_display_id`, and `chrome_graphics_pipeline_inputs_to_surface_frames`; duplicate suppression via `row_number()`; `task_start_time_ts` reconstruction from `current_task.event_offset_from_task_start_time_us`. Dependencies: `thread_slice`, `slice`, `args`, and `slices.with_context`; specific arg keys under `chrome_graphics_pipeline.*`. Integration role: bridge between input pipeline ids and renderer/viz frame pipelines. Risks/study notes: dedup logic assumes “last duplicate wins”; `surface_frame_trace_id = -1` is normalized to `NULL`; joins to aggregated ids depend on flattened `args` rows for array-like fields.
