# Research: sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice.cc`
Implements `experimental_flat_slice(start_ts, end_ts)` and the core flattening algorithm that converts nested per-track slice stacks into “deepest active slice only” segments plus sentinel gaps. Important symbols are `ComputeFlatSliceTable`, per-track `ActiveSlice`/`Track`, sentinel insertion, and post-pass termination; risks/study notes are intentional exclusion of slices starting before `start_bound`, ignored instant slices, and potentially expensive full-table iteration before time filtering optimization.
