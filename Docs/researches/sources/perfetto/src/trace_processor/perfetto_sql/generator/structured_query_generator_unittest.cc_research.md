# Research: sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator_unittest.cc

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/generator/structured_query_generator_unittest.cc`
- Purpose: exhaustive golden/validation test suite for `StructuredQueryGenerator`, asserting generated SQL text, collected module/preamble metadata, shared-query handling, and validation failures.
- Important symbols: `ToProto` converts textproto into `PerfettoSqlStructuredQuery` bytes using `kPerfettosqlDescriptor`; `EqualsIgnoringWhitespace` normalizes SQL formatting differences; tests use `Generate`, `GenerateById`, `AddQuery`, `ComputeReferencedModules`, `ComputePreambles`, and `referenced_queries`.
- Coverage visible here: table/sql/simple-slices sources; filters and nested experimental filter groups; column projection/transforms; aggregations (`SUM`, `COUNT`, `COUNT_DISTINCT`, `MEDIAN`, `PERCENTILE`, `CUSTOM`, duration-weighted mean); joins, unions, add-columns, filter-in, interval intersect, filter-to-intervals, create-slices, counter-intervals, time-range, order/limit/offset, shared query inlining, CTE collision avoidance, SQL formatting.
- Dependencies/integration: relies on generated proto descriptors, `protozero::TextToProto`, gTest/gMock, and status matchers; acts as the behavioral spec for the generator’s SQL contract and module dependency reporting.
- Risks/study notes: this is heavily string-golden based, so benign formatting changes will break tests; many tests intentionally show no identifier sanitization/escaping for user-supplied expressions and partition columns, which documents a trust-the-input model and corresponding SQL-injection/invalid-SQL risk at generation time.
