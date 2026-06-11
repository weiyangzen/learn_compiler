# Research: sources/perfetto/src/trace_processor/plugins/winscope_proto_to_args_with_defaults/winscope_proto_to_args_with_defaults.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_proto_to_args_with_defaults/winscope_proto_to_args_with_defaults.cc`
Purpose: implements a static table function that re-parses stored winscope proto blobs into an args table, including default-valued fields and optional deinterning. Important symbols are `WinscopeProtoToArgsWithDefaults`, nested `Cursor`, `GetProtoToInternedData`, `Delegate` (a `ProtoToArgsParser::Delegate`), `InsertRows`, and the plugin registration class; deinterning converts `*_iid` integer fields into string rows via winscope interned-data tables. Dependencies include dataframe access, descriptor-based args parsing, base64 decode, winscope proto mapping, and plugin registration with a dependency on `winscope_importer::WinscopeImporter`. Risks/study: some delegate methods `PERFETTO_FATAL` on unsupported shapes (`AddPointer`, `AddJson`, array indexing), base64 decode is assumed successful, grouping behavior merges rows by key for some tables, and root WM rows are intentionally skipped by mapping policy.
