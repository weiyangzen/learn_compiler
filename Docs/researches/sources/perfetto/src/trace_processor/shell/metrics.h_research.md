# Research: sources/perfetto/src/trace_processor/shell/metrics.h

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/metrics.h`
Purpose: declarations for v1 metrics helpers and data types.

Important symbols/configuration: `MetricV1OutputFormat`, `MetricNameAndPath`, `MetricExtension`, plus loader/runner/pool functions.

Dependencies/integration: included by common flags, interactive mode, and metrics subcommand.

Risks/study notes: public surface is broad; most v1 metrics orchestration is here rather than in the subcommand itself.
