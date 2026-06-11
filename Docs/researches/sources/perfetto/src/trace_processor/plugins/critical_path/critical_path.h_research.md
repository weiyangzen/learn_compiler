# Research: sources/perfetto/src/trace_processor/plugins/critical_path/critical_path.h

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/critical_path/critical_path.h`
Documents the two backing intrinsics and the emitted schema `(root_id, depth, ts, dur, blocker_id, blocker_utid, parent_id)`. The header is useful as the contract for downstream flattening via `_intervals_flatten`.
