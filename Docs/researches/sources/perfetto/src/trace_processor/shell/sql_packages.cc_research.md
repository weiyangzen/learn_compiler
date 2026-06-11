# Research: sources/perfetto/src/trace_processor/shell/sql_packages.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/sql_packages.cc`
Purpose: loads filesystem SQL packages/stdlib overrides into the trace processor and registers arbitrary files for importers.

Important symbols/configuration: `ParsePackagePath` splits `PATH[@PKG]`. `IncludeSqlPackage` derives package name, recursively finds `.sql`, skips module paths containing `.`, reads contents, computes import keys via `sql_modules::GetIncludeKey`, groups by package, and calls `RegisterSqlPackage`. `LoadOverridenStdlib` similarly rebuilds stdlib packages with `allow_override=true`. `RegisterAllFilesInFolder` mmaps every file and registers it via `RegisterFileContent`.

Dependencies/integration: invoked from `SetupTraceProcessor` in common flags. Uses `sql_modules` naming helpers and `TraceBlob::FromMmap`.

Risks/study notes: override function name is misspelled `LoadOverridenStdlib` in API; package root inference requires a slash in the path; recursive registration includes every file in a folder for importer access, not just SQL.
