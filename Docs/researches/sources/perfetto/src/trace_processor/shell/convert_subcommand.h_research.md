# Research: sources/perfetto/src/trace_processor/shell/convert_subcommand.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/convert_subcommand.h`
Purpose: declaration/storage for the `convert` subcommand.

Important symbols/configuration: `ConvertSubcommand` subclasses `Subcommand` and stores one field per forwarded CLI option, including multi-valued `proguard_maps_`.

Dependencies/integration: paired directly with `convert_subcommand.cc`; no additional logic here.

Risks/study notes: field layout mirrors synthetic argv generation; any new flag must be added in both `GetFlags` and `Run`.
