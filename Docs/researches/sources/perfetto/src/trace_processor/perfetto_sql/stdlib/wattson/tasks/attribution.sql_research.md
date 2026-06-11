# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/attribution.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/attribution.sql`
Purpose: performs task-level attribution for CPU/DSU and GPU power. Important symbols: `_gpu_tasks_attribution` shares total GPU power equally across concurrent active tasks; `_unioned_wattson_estimates_mw` flattens continuous per-CPU rails plus DSU into a `(ts,dur,cpu,estimated_mw)` stream; `_estimates_w_tasks_attribution` intersects those estimates with `_wattson_task_slices`; `_gpu_estimates_w_tasks_attribution` combines active-task GPU attribution with idle-gap attribution and package lookup; `_wattson_cpus` lists physical CPUs with estimates. Dependencies/integration: bridges UI continuous estimates, GPU task/gap tables, task slices, device CPU inventory, and GPU estimates. Risks/study notes: GPU attribution is deliberately simple proportional sharing by active-task count; DSU is encoded as `cpu = -1` and GPU as `cpu = -2`, so consumers must treat negative CPU IDs as pseudo-rails rather than physical CPUs.
