# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/task_slices.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/task_slices.sql`
Purpose: builds the canonical task timeline used for CPU power attribution, including IRQ flattening and swapper gap reconstruction. Important symbols: `_idle_exits` marks active-state spans from `_adjusted_deep_idle`; `_task_wo_irq_infos` joins sched/thread/process/package metadata; `_hard_irq_flattened_slices`, `_soft_irq_slices`, `_all_irqs_flattened_slices`, and `_irq_w_tasks_info` normalize IRQ preemption; `_active_state_w_tasks` attaches tasks to idle-exit groups; `_task_causing_idle_exit` chooses the first causal task, preferring non-IRQ tasks; `_wattson_task_slices` keeps only causal-and-after activity and fills inter-island gaps with synthetic swapper rows. Dependencies/integration: uses Android process metadata, interval utilities, Linux IRQ views, CPU idle state, and helper macros. Risks/study notes: this file encodes most of the attribution policy, especially “IRQs before the causal task do not get power”; synthetic IRQ IDs are hashes of names, which is pragmatic but not collision-proof.
