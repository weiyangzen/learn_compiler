# Research: sources/perfetto/src/trace_processor/shell/metrics_subcommand.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/metrics_subcommand.cc`
Purpose: implements deprecated `metrics` subcommand for v1 metrics.

Important symbols/configuration: flags include `--run`, `--pre`, `--output`, `--post-query`, `--perf-file`, `-i`. `Run` requires `--run` and trace file, loads trace, optionally runs a pre-query, loads/registers metrics, chooses output format, runs metrics, optionally runs post-query, writes perf timing, optionally opens interactive shell, and writes metatrace.

Dependencies/integration: depends on shared config/setup/load logic, `metrics.cc`, `query.cc`, `interactive.cc`, and `metatrace.cc`.

Risks/study notes: assumes `ctx.global->metric_descriptor_pool` was pre-populated elsewhere; if absent, `PERFETTO_CHECK` aborts. Default output is text proto.
