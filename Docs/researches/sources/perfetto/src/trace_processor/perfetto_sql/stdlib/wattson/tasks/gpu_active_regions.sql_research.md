# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/gpu_active_regions.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/gpu_active_regions.sql`
Purpose: classifies contiguous GPU-active regions and attributes “gaps” inside those regions to users or idle. Important symbols: `_gpu_active_regions` groups contiguous `_gpu_freq_idle` spans where `freq > 0`; `_gpu_active_region_tasks` and `_gpu_active_region_boundaries` locate tasks inside each region; `_all_gaps`, `_gaps_in_active_regions`, and `_gpu_active_region_gaps` decide whether zero-task gaps belong to the first task in-region or to UID `-1`; `_gpu_gap_attribution` assigns actual `gpu_mw` to those gaps. Dependencies/integration: uses GPU freq state, GPU task count/tasks, GPU estimates, interval intersection, and helpers. Risks/study notes: the gap-classification policy is asymmetric and only attributes pre-first-task gaps to `first_uid`; everything else defaults to idle, so long in-region idle pockets after task activity are intentionally not charged forward.
