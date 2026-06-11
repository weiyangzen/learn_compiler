# Research: sources/perfetto/protos/perfetto/trace/track_event/counter_descriptor.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/track_event/counter_descriptor.proto`
Purpose: defines metadata for counter tracks. Important symbols: `BuiltinCounterType`, `Unit`, `type`, `categories`, `unit_name`, `unit_multiplier`, `is_incremental`, `y_axis_share_key`. Integration role: embedded in `TrackDescriptor.counter` and interpreted by `TrackEvent.TYPE_COUNTER`. Risks/study: incremental counters are sequence-local and reset on incremental-state clear; built-in counters imply units even if unset.
