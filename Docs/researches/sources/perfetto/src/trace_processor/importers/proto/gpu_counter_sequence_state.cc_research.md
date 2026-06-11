# Research: sources/perfetto/src/trace_processor/importers/proto/gpu_counter_sequence_state.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/gpu_counter_sequence_state.cc`
Trivial constructor/destructor file for `GpuCounterSequenceState`. It exists mainly to instantiate the custom incremental-state type used by GPU counter parsing. No logic is present beyond plumbing. Integration value is in enabling separate compilation and a stable custom-state RTTI slot.
