# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/self_dur.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/slices/self_dur.sql`
- Purpose: compute `slice_self_dur` by subtracting summed child durations from each slice duration, using helper `_slice_children_dur`. Integration: simple self-time metric for flamegraphs/summary analysis. Risk: assumes child durations sum cleanly within parent duration, which is valid only if slice nesting is well-formed.
