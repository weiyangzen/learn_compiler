# Research: sources/perfetto/src/trace_processor/shell/sql_packages.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/sql_packages.h`
Purpose: declarations for SQL package/stdlib/file registration helpers.

Important symbols/configuration: exposes `ParsePackagePath`, `IncludeSqlPackage`, `LoadOverridenStdlib`, `RegisterAllFilesInFolder`.

Dependencies/integration: used by common flag setup.

Risks/study notes: typo in exported function name becomes part of the internal API.
