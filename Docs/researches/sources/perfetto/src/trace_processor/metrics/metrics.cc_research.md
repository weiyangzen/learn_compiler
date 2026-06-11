# Research: sources/perfetto/src/trace_processor/metrics/metrics.cc

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/metrics.cc`
Purpose: core implementation for SQL-to-proto metric construction, repeated-field aggregation, SQL helper functions, metric execution, and final metric proto assembly.

Important symbols/configuration: `ValidateSingleNonEmptyMessage`, `ProtoBuilder`, `RepeatedFieldBuilder`, `TemplateReplace`, SQL functions `NullIfEmpty`, `BuildProto`, `RunMetric`, `UnwrapMetricProto`, `RepeatedField`, and top-level `ComputeMetrics`.

Dependencies/integration: heavily depends on descriptor metadata, protozero builders/decoders, SQLite UDF wrappers, `PerfettoSqlConnection`, and `SqlMetricFile` definitions.

Risks: proto typing is strict and errors surface at runtime; `TemplateReplace` is a simple `{{name}}` substitution with no escaping; `RunMetric` executes SQL text after substitution, so metric files are trusted code; `ComputeMetrics` expects output tables with exactly one blob column and at most one row.

Study notes: this is the most important file for understanding how SQL metrics become binary metric protos and how nested/repeated proto values are transported through SQLite as blobs.
