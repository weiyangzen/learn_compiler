# Research: sources/perfetto/src/trace_processor/plugins/descendant/descendant.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/descendant/descendant.cc`
Implements dynamic table function `descendant_slice(start_id)` by scanning candidate slices on the same track/time range and validating ancestry at ambiguous boundaries via `IsAncestor`. Important pieces are `GetDescendantsInternal`, the optimized cursor filters `(ts >=, track_id ==, depth >, ts <=)`, and materialization into `SliceSubsetTable`; the main risk is boundary-heavy correctness, especially for zero-duration or open-ended slices, which the code addresses with explicit parent-chain verification.
