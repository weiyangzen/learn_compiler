# Research: sources/perfetto/src/trace_processor/plugins/span_join_operator/span_join_operator.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/span_join_operator/span_join_operator.h`
Declares the span join module and most of its algorithmic state. Key items are `EmitShadowType`, `TableDescriptor`, `TableDefinition`, `Query`’s explicit slice-state machine, dynamic column mapping via `ColumnLocator`, and `PartitioningType`. Dependencies include SQLite module infrastructure, status/logging/string helpers, and `SqlValue` typing. Integration role: documents the operator semantics and exposes enough structure for tests and module registration. Study note: comments are strong here and effectively act as the design doc for shadow slices and partition behavior.
