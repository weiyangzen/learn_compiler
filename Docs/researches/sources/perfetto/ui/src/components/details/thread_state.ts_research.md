# Research: sources/perfetto/ui/src/components/details/thread_state.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/details/thread_state.ts`
- Purpose: computes and renders a hierarchical breakdown of a time interval by thread state, cluster type, CPU, and blocked function.
- Important symbols: internal `Node` tree, `BreakdownByThreadState`, `breakDownIntervalByThreadState()`, `BreakdownByThreadStateTreeNode`.
- Dependencies/integration: queries `sched_time_in_state_and_cpu_for_thread_in_interval(...)` plus Perfetto modules `sched.time_in_state`, `sched.states`, and `android.cpu.cluster_type`; renders with `TreeNode` and `DurationWidget`.
- Risks/study notes: child ordering follows query/insertion order, not explicit sorting; percentage math converts bigint durations to JS `Number`, which can lose precision on very large totals.
