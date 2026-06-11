# Research: sources/perfetto/src/trace_processor/plugins/stdlib_docs/stdlib_docs.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/stdlib_docs/stdlib_docs.cc`
Purpose: implements a plugin exposing stdlib documentation metadata as intrinsic static table functions. Core symbols are `ParseModule`, `SerializeEntries`, and four `StaticTableFunction` subclasses for modules, tables, functions, and macros. Dependencies include `PerfettoSqlConnection` package/module lookup, `stdlib_doc::ParseStdlibModule`, generated tables from `tables_py.h`, `StringPool`, JSON serialization, and plugin registration. Integration role: bridges raw SQL module source into queryable docs tables like `__intrinsic_stdlib_modules` and per-module metadata tables consumed by higher-level SQL tooling. Risks: repeated parse/JSON serialization on each cursor run can be expensive; parse errors are only debug-logged, so partial/bad docs may silently degrade; `cols`/`args` are serialized JSON strings, not structured nested tables. Study notes: null input returns empty output for per-module functions; wrong argument types become SQL errors; plugin registration is explicit via `RegisterPlugin()` and function-local static `PluginRegistration`.
