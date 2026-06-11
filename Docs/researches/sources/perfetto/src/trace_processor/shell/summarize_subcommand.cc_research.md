# Research: sources/perfetto/src/trace_processor/shell/summarize_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/summarize_subcommand.cc`
Purpose: implements `summarize`, the newer summary/metrics-v2 path.

Important symbols/configuration: `GuessSummarySpecFormat` uses extension or printable-byte sniffing. `Run` takes a trace file plus positional summary spec files, loads specs into `TraceSummarySpecBytes`, configures `TraceSummaryComputationSpec` from `--metrics-v2` and `--metadata-query`, chooses text/binary output format, calls `TraceProcessor::Summarize`, optionally runs a post-query, writes perf timing, optionally opens REPL, and writes metatrace.

Dependencies/integration: depends on trace summary public/internal types (`summary.h`), shared trace loading/query helpers, and interactive shell.

Risks/study notes: if `--post-query` is set, binary/text summary output is suppressed and only post-query output is emitted; spec detection is heuristic for non-`.pb`/`.textproto` names.
