# Research: sources/perfetto/src/trace_processor/plugins/critical_path/critical_path.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/critical_path/critical_path.cc`
Provides two intrinsics backing critical-path computation for scheduler spans: `WakeupGraphAgg` aggregates rows into a `WakeupGraph`, and `CriticalPathWalk` walks causal chains into `CriticalPathWalkTable` rows via iterative DFS over `Frame{node_id,window_start,window_end,depth,parent_node_id}`. Integration depends on generated table code and wakeup-graph pointer types; risks/study notes are the nuanced time-window clipping logic (`idle_dur`, `prev_id`, `waker_id`) and the visible oddity that `CriticalPathWalk` inherits `sqlite::AggregateFunction` yet is registered in `RegisterFunctions`, which is worth checking in the bindings layer.
