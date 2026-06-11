# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CpuidleTimeInState/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuidleTimeInState/index.ts`
- Purpose: registers counter tracks for aggregate and per-CPU idle residency percentages by idle state.
- Important symbols: helper `addCounterTrack`, plus `addIdleStateTrack` and `addPerCpuIdleStateTrack`; plugin depends on `StandardGroupsPlugin`.
- Dependencies/integration: includes SQL module `linux.cpu.idle_time_in_state`, queries `linux_cpu_idle_time_in_state_counters` and `linux_per_cpu_idle_time_in_state_counters`, and creates materialized `CounterTrack`s inserted under standard CPU groups.
- Behavior: two summary groups are created, one for aggregate state percentages and one for per-CPU state percentages, each only added if child tracks exist.
- Risks: state names are interpolated directly into SQL string literals; track creation is awaited sequentially, which is simpler but potentially slower with many states/CPUs.
- Study notes: the plugin exposes derived metric tables as ordinary counter tracks with fixed 0–100 percent bounds.
