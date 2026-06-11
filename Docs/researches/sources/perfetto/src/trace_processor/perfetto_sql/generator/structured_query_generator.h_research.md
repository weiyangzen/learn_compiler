# Research: sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator.h

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator.h`
Purpose: public API for generating SQL from `PerfettoSqlStructuredQuery` protos, with support for shared-query registries and dependency tracking.

- Important symbols:
  - `StructuredQueryGenerator::Query`: summarized shared-query output (`id`, `table_name`, `sql`).
  - `QueryProto`: owned raw proto bytes.
  - `Generate` / `GenerateById`: emit SQL, optionally inlining shared queries.
  - `AddQuery`: registers a shared query by id.
  - `ComputeReferencedModules`, `ComputePreambles`, `referenced_queries`.
- Dependencies: status/status-or, flat hash map, generated structured-query proto header.
- Integration role: caller-facing facade over the generator implementation; stores persistent shared-query/module/preamble state across calls.
- Risks:
  - State is cumulative across calls; referenced modules, preambles, and shared queries are not scoped per generation request.
  - `QueryProto` stores raw bytes, so schema changes require matching decoder logic.
- Study notes: comments make the intended contract explicit: generated SQL assumes referenced modules and shared queries are materialized by the caller unless inlining is requested.
