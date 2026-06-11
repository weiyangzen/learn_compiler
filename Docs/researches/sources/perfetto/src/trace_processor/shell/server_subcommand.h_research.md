# Research: sources/perfetto/src/trace_processor/shell/server_subcommand.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/server_subcommand.h`
Purpose: declaration for `server`.

Important symbols/configuration: stores port, bind address, and comma-separated CORS origins string.

Dependencies/integration: implementation-only state carrier.

Risks/study notes: no parsing/validation in header; port is kept as string.
