# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_parser.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_parser.cc`
- Purpose: converts `ArtMethodEvent`s into thread-scoped slices representing Java/Kotlin method execution.
- Important symbols/config: `kArtMethodTracingBlueprint` defines the track family; `Parse` interns/updates thread names, begins slices on enter, ends on exit, and attaches optional `pathname`/`line_number` args.
- Dependencies/integration: relies on `process_tracker`, `track_tracker`, `slice_tracker`, and `ArgsTracker`.
- Risks/study notes: exit events blindly call `slice_tracker->End` on the thread track, so stack correctness depends on tokenizer preserving per-thread nesting/order.
