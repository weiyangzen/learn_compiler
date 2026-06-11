# Research: sources/perfetto/src/trace_processor/metrics/sql/BUILD.gn

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/BUILD.gn`
Purpose: groups SQL metric source files and generates the amalgamated header consumed by C++ metrics code.

Important symbols/configuration: `perfetto_sql_source_set("misc_sql")` and `perfetto_amalgamated_sql_header("gen_amalgamated_sql_metrics")`; includes Android, Chrome, common, experimental, and WebView SQL bundles.

Dependencies/integration: the generated header becomes a public dependency of the C++ `metrics` source set.

Risks: amalgamation means SQL module naming/path conventions matter; adding/removing source sets affects compiled-in metric inventory.

Study notes: this is build-time packaging, not runtime logic.
