# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/idle.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/cpu/idle.sql`
Purpose: creates a unified CPU idle timeline, using real cpuidle counters when present or approximating idle/active from the swapper thread otherwise, then adjusts deep-idle exits by device-specific offsets. Important symbols: `_wattson_cpuidle_counters_exist` is the feature flag; `_unified_idle_state` merges counter-derived transitions or synthesized swapper transitions; `_adjusted_deep_idle` extends active entry backward by `offset_ns`, applies optional device idle remapping, and emits gap-filling NULL slices for missing CPUs. Dependencies/integration: driven by device tables such as `_deepest_idle`, `_filtered_deep_idle_offsets`, and `_idle_state_map_override`. Risks/study notes: fallback idle modeling collapses to effectively two states and is intentionally crude; magic values `4294967295` and `-1` encode active/deep-idle semantics and are easy to mishandle; the deep-idle extension changes timestamps, so downstream attribution is intentionally not a raw reflection of source events.
