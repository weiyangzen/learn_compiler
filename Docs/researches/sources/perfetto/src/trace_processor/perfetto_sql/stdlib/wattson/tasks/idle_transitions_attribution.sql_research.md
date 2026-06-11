# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/idle_transitions_attribution.sql

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/tasks/idle_transitions_attribution.sql`
Purpose: assigns the cost of deep-idle exit transitions to the task responsible for waking the CPU, and balances that cost against swapper. Important symbols: `_idle_w_tasks` groups tasks around `_idle_exits` and identifies first non-idle task plus related swapper slices; `_idle_transition_cost` intersects those slices with `_system_state_mw` and selects the CPU-specific rail; `_filter_idle_attribution(ts,dur)` exposes a reusable window filter and adds a negative balancing row for swapper (`utid/upid/uid = 0`). Dependencies/integration: depends on task slices, full system estimates, interval intersection, and helper macros. Risks/study notes: attribution logic is group-based and treats singleton wakeups specially; CPU-to-rail dispatch is hardcoded with a CASE over 0..7; swapper balancing is convenient for net accounting but creates synthetic negative energy rows that downstream aggregators must understand.
