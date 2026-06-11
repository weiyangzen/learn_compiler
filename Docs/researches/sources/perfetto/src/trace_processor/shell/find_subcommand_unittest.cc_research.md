# Research: sources/perfetto/src/trace_processor/shell/find_subcommand_unittest.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/find_subcommand_unittest.cc`
Purpose: unit tests for `FindSubcommandInArgs`, using a fake subcommand implementation.

Important symbols/configuration: `FakeSubcommand` is a minimal `Subcommand`; `ArgvHolder` creates mutable `argv` arrays. Tests cover empty argv, flags-only argv, unknown positional args, successful subcommand detection, skipping flag arguments, and finding subcommands after flags.

Dependencies/integration: validates shell dispatch logic in `subcommand.cc`.

Risks/study notes: tests only cover explicit `flags_with_arg`; short-option argument skipping beyond that set is not exercised here.
