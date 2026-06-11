# Research: sources/perfetto/src/trace_processor/shell/metatrace.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/metatrace.h`
Purpose: declarations for metatrace parsing and writing helpers.

Important symbols/configuration: exposes `ParseMetatraceCategories` and `MaybeWriteMetatrace`.

Dependencies/integration: imported widely across shell code.

Risks/study notes: namespace is `perfetto::trace_processor`, not `shell`, matching its cross-subcommand utility role.
