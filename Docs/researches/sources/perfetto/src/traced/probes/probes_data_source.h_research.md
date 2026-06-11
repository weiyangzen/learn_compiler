# Research: sources/perfetto/src/traced/probes/probes_data_source.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/probes_data_source.h`
Defines the common traced-probes data-source contract. Important symbols: nested `Descriptor` with `name`, `flags`, and optional `fill_descriptor_func`; virtual `Start`, `Flush`, and optional `ClearIncrementalState`; shared state includes `priority_boost`, immutable `tracing_session_id`, `descriptor`, and mutable `started`. Dependencies are tracing basic types and `ScopedSchedBoost`; risk/study note: incremental-state support is opt-in via descriptor flags, and the default `ClearIncrementalState` only logs an error.
