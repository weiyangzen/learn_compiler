# Research: sources/perfetto/src/trace_processor/shell/export_subcommand.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/export_subcommand.h`
Purpose: declaration for the `export` subcommand.

Important symbols/configuration: only persistent state is `output_path_`.

Dependencies/integration: standard `Subcommand` interface only.

Risks/study notes: minimal wrapper; most behavior lives in `.cc`.
