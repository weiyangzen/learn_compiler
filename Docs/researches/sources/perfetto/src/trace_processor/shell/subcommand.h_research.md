# Research: sources/perfetto/src/trace_processor/shell/subcommand.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/subcommand.h`
Purpose: shared CLI abstraction for all shell subcommands.

Important symbols/configuration: `FlagSpec` models long/short flags plus a handler callback. `StringFlag` and `BoolFlag` are convenience builders. `SubcommandContext` carries platform/global state and positional args. `Subcommand` defines the interface. `FindSubcommandResult`/`FindSubcommandInArgs` support early argv scanning.

Dependencies/integration: foundational shell interface used by every subcommand and parser utility.

Risks/study notes: flag handlers are arbitrary lambdas mutating captured state; the API assumes subcommand instances retain parsing state across a run.
