# Research: sources/perfetto/src/trace_processor/metrics/metrics.h

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/metrics.h`
Purpose: declarations for metric file metadata, proto builders, SQLite metric helper functions, and `ComputeMetrics`.

Important symbols/configuration: `SqlMetricFile`, `ProtoBuilder`, `RepeatedFieldBuilder`, `TemplateReplace`, SQLite function structs, and the `ComputeMetrics` API.

Dependencies/integration: couples descriptor utilities, protozero, `PerfettoSqlConnection`, and SQLite function bindings.

Risks: `SqlMetricFile` requires consistent `proto_field_name`/`output_table_name` pairing; repeated-field encoding depends on `ProtoBuilderResult` wrapper conventions matching the `.cc` implementation.

Study notes: good map of the metric subsystem surface area before diving into implementation.
