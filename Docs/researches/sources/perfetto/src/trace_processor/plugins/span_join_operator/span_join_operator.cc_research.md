# Research: sources/perfetto/src/trace_processor/plugins/span_join_operator/span_join_operator.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/span_join_operator/span_join_operator.cc`
Large implementation of the span-join virtual table. It parses table descriptors (`table [PARTITIONED col]`), introspects child schemas, validates required `ts`/optional `dur`/partition columns, synthesizes a virtual schema, encodes pushdown constraints into `idxStr`, and runs two child `Query` state machines that emit real slices and synthetic shadow spans to support inner/left/outer semantics across unpartitioned, same-partition, and mixed-partition inputs. Important symbols include `TableDescriptor`, `TableDefinition`, `Query`, `PartitioningType`, `EmitShadowType`, `FindOverlappingSpan`, and custom `source_geq` constraint overloading. Dependencies are SQLite virtual table APIs, `PerfettoSqlConnection`, SQL-source execution, string utilities, metatrace, and status helpers. Integration role: foundational interval-join operator for time-span relational queries in Perfetto SQL. Risks/study notes: logic is subtle around shadow generation, null partition skipping, and duration `-1`/missing-dur handling; correctness relies on child queries ordered by partition then `ts`.
