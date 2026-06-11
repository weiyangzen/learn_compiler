# Research: sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice_unittest.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/experimental_flat_slice_unittest.cc`
Tests the flattening algorithm on nested stacks, back-to-back slices with gaps, deep nesting, and bound clipping. The expected zero-duration sentinel rows are especially useful for understanding how the implementation marks transitions.
