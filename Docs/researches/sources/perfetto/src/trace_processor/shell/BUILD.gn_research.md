# Research: sources/perfetto/src/trace_processor/shell/BUILD.gn

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/BUILD.gn`
Purpose: defines GN targets for the trace processor shell, its subcommand base, and one unit test target.

Important symbols/configuration: `source_set("shell")` aggregates all shell sources; optional deps are gated by `enable_perfetto_trace_processor_linenoise` and `enable_perfetto_trace_processor_httpd`; `public_deps` exposes the public trace processor API. `source_set("subcommands")` isolates shared subcommand plumbing; `source_set("unittests")` currently only builds `find_subcommand_unittest.cc`.

Dependencies/integration: shell links trace processor core, RPC transports, trace summary, symbolization/deobfuscation, metrics, traceconv, protobuf, and platform deps from `perfetto.gni`.

Risks/study notes: build flags materially change feature surface (`linenoise`, HTTP server). Shell behavior in source files must be read with these conditional deps in mind.
