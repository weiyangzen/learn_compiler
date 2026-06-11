# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_tracker.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_tracker.h`
- Purpose: declares transition tracker API and retained per-transition state.
- Important symbols: mutators for every tracked timestamp/id/flag field, `AddArgsTo`, `Flush`, internal `transitions_infos_`.
- Dependencies: `ArgsTracker`, winscope tables, `TraceProcessorContext`.
- Integration role: central mutable state holder for shell transitions during parsing.
- Risks: uses `std::unordered_map<int32_t, TransitionInfo>` without visible include in this header snippet, relying on transitive inclusion elsewhere.
- Study notes: caller contract is implicit: create transition via `AddArgsTo` before any setter use.
