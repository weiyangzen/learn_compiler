# Research: sources/perfetto/src/trace_processor/shell/metatrace.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/metatrace.cc`
Purpose: parses metatrace category strings and optionally serializes metatrace output to disk.

Important symbols/configuration: `ParseMetatraceCategories` lowercases comma-separated tokens and maps them to `MetatraceCategories` bits, with `"all"`/`"*"` special handling. `MaybeWriteMetatrace` disables metatracing, reads serialized bytes, opens target file with `0600`, and writes all bytes.

Dependencies/integration: used by common flag setup and multiple subcommands on exit or signal handling.

Risks/study notes: unknown category causes `exit(1)` rather than returning a status; write path returns generic errors without `errno` detail.
