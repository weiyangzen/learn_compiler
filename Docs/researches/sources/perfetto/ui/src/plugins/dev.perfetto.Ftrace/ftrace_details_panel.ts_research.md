# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_details_panel.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/ftrace_details_panel.ts`
- Purpose: details panel for a single ftrace event, including parsed arguments.
- Important symbols:
  class `FtraceEventDetailsPanel`;
  `load()`/`loadArgs()`;
  render uses `DetailsShell`, `GridLayout`, `Tree`, and `Timestamp`.
- Dependencies: trace engine query against `ftrace_event`, argument helpers `parseArgs`/`renderArguments`, `__intrinsic_arg_set_to_json`.
- Integration role: attached by `createFtraceTrack` to timeline event selection.
- Risks:
  SQL interpolates `row.id` directly.
  arguments load lazily and panel state is instance-local; repeated openings re-query.
- Study notes: details view is split into “Details” and “Arguments”; it only parses args when `arg_set_id` is non-null.
