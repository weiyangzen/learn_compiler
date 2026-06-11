# Research: sources/perfetto/src/trace_processor/plugins/counter_intervals/counter_intervals.cc

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/counter_intervals/counter_intervals.cc`
Implements `__intrinsic_counter_intervals`, producing an ad hoc dataframe from a `PartitionedCounter*` plus mode string and trace end timestamp. Important details are strict handling of the first arg (`leading` supported, `lagging` rejected), fixed output schema (`id`, `ts`, `dur`, `track_id`, `value`, `next_value`, `delta_value`), sparse-null builder configuration, and per-track interval derivation where the last duration is `trace_end - last_ts`. Risks are unchecked assumptions that per-partition vectors are non-empty and aligned, the hardcoded unsupported `lagging` mode, and returned empty table behavior when the pointer arg is absent.
