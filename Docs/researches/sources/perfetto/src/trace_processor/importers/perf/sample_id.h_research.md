# Research: sources/perfetto/src/trace_processor/importers/perf/sample_id.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/sample_id.h`
- Purpose: lightweight accessor wrapper around parsed sample-id trailer state.
- Key API: `ParseFromRecord`, `ReadFrom`, getters returning `std::optional<>`, and `set_cpu` for patching CPU presence/value.
- State: stores decoded scalars plus `sample_type_` bitmask to decide which getters are valid.
- Study notes: header exposes the invariant that presence is tracked by bitmask, not by per-field optionals.
