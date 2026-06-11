# Research: sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator.cc

Source group: `group-007521-a0bbd1a3b053`
Grouped report: `Docs/researches/groups/group-007521-a0bbd1a3b053_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator.cc`
Purpose: converts `PerfettoSqlStructuredQuery` protobufs into SQL/PerfettoSQL strings, while collecting referenced modules, preambles, and shared-query materializations.

- Important symbols/flow:
  - `GetPreambleAndSql`: tokenizes raw SQL and splits “all but last statement” from the final statement.
  - `IndentLines`: formatting helper for generated SQL.
  - `QueryState`: tracks root/shared/nested query instances, parent linkage for cycle detection, generated unique table/CTE names, and final SQL.
  - `GeneratorImpl::Generate`: expands all states, optionally inlines shared queries as CTEs, and special-cases root wrappers that only add operations around `inner_query`.
  - `GenerateImpl`: dispatches query source kinds and assembles `SELECT/FROM/WHERE/GROUP BY/ORDER BY/LIMIT/OFFSET`.
  - Source generators: `Table`, `SimpleSlices`, `SqlSource`, `TimeRange`, `IntervalIntersect`, `FilterToIntervals`, `Join`, `Union`, `AddColumns`, `CreateSlices`, `CounterIntervals`, `FilterIn`, `ReferencedSharedQuery`, `NestedSource`.
  - Filter/aggregation helpers: `SingleFilter`, `Filters`, `ExperimentalFilterGroup`, `GroupBy`, `OrderBy`, `SelectColumnsAggregates`, `SelectColumnsNoAggregates`, `OperatorToString`, `AggregateToString`.
  - Public entrypoints at bottom: `StructuredQueryGenerator::Generate`, `GenerateById`, `AddQuery`, `ComputeReferencedModules`.
- Dependencies: protozero decoding, generated `structured_query.pbzero.h`, SQL tokenizer, `SqlSource`, base status/hash utilities.
- Integration role:
  - Bridges structured/protobuf query descriptions into textual SQL.
  - Collects transitive module references so callers can `INCLUDE PERFETTO MODULE ...` before executing.
  - Tracks preambles and shared queries separately from the main generated SQL.
- Risks:
  - Many SQL fragments are constructed by string concatenation with little escaping/quoting logic visible here; correctness depends on upstream proto contents being trusted or sanitized.
  - `Join` equality mode appears to use `NestedSource(...)` strings both as FROM sources and as table qualifiers in the join condition; because nested sources resolve to generated table names/CTE names this is intentional, but aliasing subtleties matter.
  - `ValidateUnionColumns` only validates explicitly specified select-column metadata, not actual runtime SQL schemas.
  - `ExperimentalFilterToIntervals` partitioned merge only uses the first partition column for merge, even if multiple are used later for intersection.
- Study notes:
  - Shared-query cycle detection walks parent chain by query id.
  - The generator references required stdlib modules by hardcoded names like `slices.with_context`, `intervals.intersect`, `counters.intervals`.
