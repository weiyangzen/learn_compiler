# Research: sources/perfetto/src/trace_processor/shell/query_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/query_subcommand.cc`
Purpose: implements `query`, including plain SQL execution and advanced structured-query mode backed by summary specs.

Important symbols/configuration: `IsTextproto` heuristically detects spec encoding; `LoadSpecIntoSummarizer` reads spec files, textproto-converts when needed, calls `Summarizer::UpdateSpec`, and surfaces per-query spec errors. Main `Run` resolves SQL source from positional arg, `-f`, stdin flag, or piped stdin; loads trace; installs SIGINT query interruption; runs SQL and optional REPL/perf/metatrace. `RunStructuredQuery` loads summary specs, creates a `Summarizer`, runs a query by ID, then selects from the generated table.

Dependencies/integration: ties together trace loading, SQL execution, interactive shell, metatrace, textproto conversion, and trace summary APIs.

Risks/study notes: SQL source precedence is positional > stdin > file-read-later; structured-query mode bypasses normal SQL source logic entirely; the textproto sniffing heuristic uses printable/whitespace bytes and may misclassify edge cases.
