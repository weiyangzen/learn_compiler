# Research: sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/tables.py

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_flat_slice/tables.py`
Defines SQL table `experimental_flat_slice` with visible slice identity/timing columns plus hidden `start_bound`/`end_bound`. The schema documents this as a slice-group experimental table and preserves `source_id` so consumers can map flat rows back to original slices.
