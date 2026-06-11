# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_tracker.cc

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/shell_transitions_tracker.cc`
- Purpose: owns mutable transition rows across multi-packet ingestion and computes final status/duration fields on flush.
- Important symbols: `TransitionInfo {row_id, ArgsTracker}`; setters mutate row references in `window_manager_shell_transitions`; `Flush` calls `SetStatusesAndDurations` then clears state; status derivation recognizes `merged`, `played`, and `aborted`.
- Dependencies: trace storage row references, stats tracker, `ArgsTracker`.
- Integration role: stateful accumulator paired with `ShellTransitionsParser`.
- Risks: `GetRowReference` fails if a setter is called before `AddArgsTo`/initialization and only increments a parse-error stat; status inference is order/heuristic-based and assumes merged transitions are never dispatched.
- Study notes: `ArgsTracker` flush is destructor-driven, so clearing `transitions_infos_` is an intentional commit point.
