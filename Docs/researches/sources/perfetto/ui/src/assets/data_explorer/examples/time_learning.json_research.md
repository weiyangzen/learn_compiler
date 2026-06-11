# Research: sources/perfetto/ui/src/assets/data_explorer/examples/time_learning.json

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/data_explorer/examples/time_learning.json`
- Purpose: tutorial asset focused on time-based composition, contrasting `filter_during` with `interval_intersect`.
- Important symbols/config: one path finds slices on `track_id = 7` during intervals where `thread_state.cpu = 2`; another path uses `interval_intersect` between filtered `thread_state` and `simple_slices`, partitioned by `utid`.
- Dependencies/integration: uses explanatory `labels` to teach node intent; relies on node types `filter_during` and `interval_intersect` having distinct semantics for temporal filtering vs temporal joining.
- Risks/study notes: tutorial language implies semantic differences that are encoded only indirectly in the node graph, so this file is useful as behavioral documentation; root nodes include both standalone examples.
